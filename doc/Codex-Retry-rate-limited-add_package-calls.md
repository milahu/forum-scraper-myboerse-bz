# Retry rate-limited add_package calls

> fix the python script myboerse_release_importer.py
>
> currently the script fails at the rate-limiting of the pyload backend:
> ```yaml
> add_package reply.error: NetworkError.UnknownContentError: {"error": "Rate limit exceeded", "message": "Too many requests. Limit: 20 per 1", "retry_after": 1}
> 2026-11-28 19:32:13,736 ERROR Failed submitting [Sachbuch] Sian Morgan-Crossley - Wie werde ich meine Eltern los? (Ungekürzt)
> Traceback (most recent call last):
>   File "/home/user/src/milahu/forum-scraper-mygully-com-2/forum-scraper-myboerse-bz/./myboerse_release_importer.py", line 1046, in process_releases
>     submit_resolved_release(
>     ~~~~~~~~~~~~~~~~~~~~~~~^
>         state["release"],
>         ^^^^^^^^^^^^^^^^^
>     ...<4 lines>...
>         history,
>         ^^^^^^^^
>     )
>     ^
>   File "/home/user/src/milahu/forum-scraper-mygully-com-2/forum-scraper-myboerse-bz/./myboerse_release_importer.py", line 963, in submit_resolved_release
>     response = pyload.add_package(release.package_name, urls, args.passwords)
>   File "/home/user/src/milahu/forum-scraper-mygully-com-2/forum-scraper-myboerse-bz/./myboerse_release_importer.py", line 568, in add_package
>     package_id = self.request(self.client.add_package, name=repr(name), links=repr(links), dest=0)
>   File "/home/user/src/milahu/forum-scraper-mygully-com-2/forum-scraper-myboerse-bz/./myboerse_release_importer.py", line 555, in request
>     raise RuntimeError(f"{method.__name__} failed ({result[0].name})")
> RuntimeError: add_package failed (UnknownContentError)
> ```
>
> the script should wait and retry calling the add_package API endpoint

<details><summary>2 previous messages</summary>

> I’ll inspect how the importer handles pyLoad errors and update `add_package` to retry after the delay returned by the backend.
>
> <details><summary>Edited a file, explored 2 files, a search, 3 lists, ran 3 commands</summary>
>
> - Ran `git status --short; rg --files --hidden -g AGENTS.md -g '*pyload*' -g '*importer*'; sed -n '485,600p' myboerse_release_importer.py; head -85 myboerse_release_importer.py`
>
> <details><summary>Explored 2 files, a search, 3 lists</summary>
>
> - Searched for `def |reply.error|callback\(` in `pyload_client.py`
> - Listed files in `pyload-qt`
> - Listed files
> - Read `./src/pyload-qt/src/pyload_qt/pyload_client.py`
> - Read `./.gitmodules`
> - Listed files in `.agents`
>
> </details>
>
> - Wrote `./myboerse_release_importer.py` (+48 -3)
>
> - Ran `git diff --check && python -B -c 'import myboerse_release_importer; import PySide6'`
>
> - Ran `python -B - <<'PY'
> import sys
> from enum import Enum
> from types import SimpleNamespace
> from unittest.mock import Mock, patch, call
>
> import myboerse_release_importer as importer
>
> class NetworkError(Enum):
>     NoError = 0
>     UnknownContentError = 1
>
> sys.modules["PySide6.QtNetwork"] = SimpleNamespace(QNetworkReply=NetworkError)
> session = importer.PyLoadImportSession.__new__(importer.PyLoadImportSession)
> session.packages = {}
> session.client = SimpleNamespace(set_package_data=Mock())
> session.request = Mock(side_effect=[
>     (429, NetworkError.UnknownContentError, b'{"retry_after": 1.5}'),
>     (429, NetworkError.UnknownContentError, b'{"retry_after": "NaN"}'),
>     (200, NetworkError.NoError, b'42'),
>     None,
>     (500, NetworkError.UnknownContentError, b'{}'),
> ])
> with patch.object(importer.time, "sleep") as sleep:
>     assert session.add_package("Example", ["https://example.org"], "pw") == "42"
>     assert session.packages == {"example": "Example"}
>     assert sleep.call_args_list == [call(1.5), call(1)]
>     request_calls = session.request.call_args_list
>     assert request_calls[0] == request_calls[1] == request_calls[2]
>     assert request_calls[3] == call(session.client.set_package_data, package_id=42, data="{'password': 'pw'}")
>     try:
>         session.add_package("Other", [], None)
>     except RuntimeError as exc:
>         assert str(exc) == "add_package failed (UnknownContentError)"
>     else:
>         raise AssertionError("Expected HTTP 500 to fail")
>     assert sleep.call_count == 2
>     assert session.packages == {"example": "Example"}
> print("Retry, fallback, password handling, and non-429 failure passed")
> PY
> git diff --check`
>
> </details>
</details>

Fixed [myboerse_release_importer.py](./myboerse_release_importer.py). When pyLoad returns HTTP 429, the importer waits for the backend’s `retry_after` delay and retries `add_package`. It waits one second if the delay is missing or invalid. Other errors still fail immediately.

Mocked checks passed for repeated rate limits, the fallback delay, password handling, and non-429 errors. Live verification was blocked because PySide6 isn’t installed in this environment.
