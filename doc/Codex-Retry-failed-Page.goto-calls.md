# Retry failed Page.goto calls

> try to fix the python script myboerse_scraper.py
>
> currently the script fails randomly like
> ```
> 2026-11-28 19:50:02,623 ERROR Page.goto: NS_BINDING_ABORTED
> Call log:
>   - navigating to "https://mygully.com/forum/104-ha-rba-cher-und-ha-rspiele-17/showthread.php?t=5521090", waiting until "domcontentloaded"
> ```
>
> the script should wait longer for the "domcontentloaded" event, or in case of a failure, retry to call Page.goto

<details><summary>2 previous messages</summary>

> I’ll check how `myboerse_scraper.py` handles navigation, then add a longer timeout and bounded retries.
>
> <details><summary>Explored 2 lists, ran 3 commands</summary>
>
> - Ran `git status --short; rg --files --hidden -g 'AGENTS.md' -g '*scraper.py' -g '*test*' -g 'pyproject.toml'; rg -n 'goto|playwright|timeout|retry' myboerse_scraper.py`
>
> <details><summary>Explored 2 lists</summary>
>
> - Listed files
> - Listed files
>
> </details>
>
> - Ran `python3 - <<'PY'
> from pathlib import Path
>
> path = Path("myboerse_scraper.py")
> source = path.read_text()
> source = source.replace("from playwright.async_api import TimeoutError", "from playwright.async_api import Error as PlaywrightError\nfrom playwright.async_api import TimeoutError")
> import re
> source, count = re.subn(r'await page\.goto\((.+?), wait_until="domcontentloaded"\)', r'await goto_with_retry(page, \1)', source)
> assert count == 9, count
> marker = "\n\ndef safe_name"
> helper = '''
>
> async def goto_with_retry(page, url: str):
>     max_attempts = 3
>     for attempt in range(1, max_attempts + 1):
>         try:
>             return await page.goto(url, wait_until="domcontentloaded", timeout=120_000)
>         except PlaywrightError as exc:
>             retryable = isinstance(exc, PlaywrightTimeoutError) or "NS_BINDING_ABORTED" in str(exc)
>             if not retryable or attempt == max_attempts:
>                 raise
>             delay = 2 ** (attempt - 1)
>             LOG.warning(
>                 "Navigation to %s failed on attempt %d/%d (%s). Retrying in %d seconds.",
>                 url, attempt, max_attempts, str(exc).splitlines()[0], delay,
>             )
>             await asyncio.sleep(delay)
> '''
> source = source.replace(marker, helper + marker, 1)
> path.write_text(source)
> PY
> git diff --check
> python3 -c 'import playwright, camoufox'`
>
> - Ran `python3 -B - <<'PY'
> import asyncio
> from unittest.mock import AsyncMock, patch
> import myboerse_scraper as scraper
>
> async def check():
>     abort = scraper.PlaywrightError("Page.goto: NS_BINDING_ABORTED")
>     timeout = scraper.PlaywrightTimeoutError("Page.goto timed out")
>     fatal = scraper.PlaywrightError("Page.goto: Target page has been closed")
>     url = "https://mygully.com/showthread.php?t=5521090"
>     response = object()
>     for outcomes, expected, calls, delays in [
>         ([response], response, 1, []),
>         ([abort, timeout, response], response, 3, [1, 2]),
>         ([abort, abort, abort], abort, 3, [1, 2]),
>         ([fatal], fatal, 1, []),
>     ]:
>         page = AsyncMock()
>         page.goto.side_effect = outcomes
>         with patch.object(scraper.asyncio, "sleep", new_callable=AsyncMock) as sleep:
>             try:
>                 result = await scraper.goto_with_retry(page, url)
>             except scraper.PlaywrightError as exc:
>                 result = exc
>             assert result is expected
>             assert page.goto.await_count == calls
>             for call in page.goto.await_args_list:
>                 assert call.args == (url,)
>                 assert call.kwargs == {"wait_until": "domcontentloaded", "timeout": 120_000}
>             assert [call.args[0] for call in sleep.await_args_list] == delays
>
> asyncio.run(check())
> print("Navigation checks passed")
> PY
> git diff --stat
> rg -n 'page.goto|goto_with_retry' myboerse_scraper.py`
>
> </details>
</details>

Updated [myboerse_scraper.py](./myboerse_scraper.py:26) so every `Page.goto` waits up to 120 seconds for `domcontentloaded`. On `NS_BINDING_ABORTED` or a navigation timeout, the scraper logs a warning and retries up to twice, waiting 1 second before the first retry and 2 seconds before the second.

Mocked checks passed for immediate success, recovery after retries, and error propagation. Live forum navigation remains unverified.
