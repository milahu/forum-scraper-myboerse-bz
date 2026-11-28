# Avoid duplicate Pyload packages

> modify the python script myboerse_release_importer.py
>
> the script should not add packages to pyload, if similar packages exist in pyload
>
> the script should use src/pyload-qt/src/pyload_qt/pyload_client.py for API requests to pyload
>
> the script should use the API endpoints "get_queue" and "get_collector" to get the full list of packages from pyload
>
> the script should try to find duplicate packages with similar names.
>
> examples:
> ```scss
> [Sachbuch] Remo H. Largo - Kinderjahre (ungekürzt) (t5598975)
> Remo H. Largo - Kinderjahre
> ```
>
> or
> ```scss
> [Sachbuch] Richard David Precht - Künstliche Intelligenz und der Sinn des Lebens - Ein Essay (un (t5892074)
> Richard David Precht - Künstliche Intelligenz und der Sinn des Lebens - Ein Essay (un
> ```
>
> or
> ```scss
> [Sachbuch] Martin Suter & Benjamin von Stuckrad-Barre - Alle sind so ernst geworden (Ungekürzt) (t6363785)
> Martin Suter & Benjamin von Stuckrad-Barre - Alle sind so ernst geworden
> ```
>
> or
> ```scss
> [Sachbuch] Svenja Reidelbach - Kein Ziel ist das Ziel (t6985843)
> Svenja Reidelbach - Kein Ziel ist das Ziel
> ```

<details><summary>4 previous messages</summary>

> I’ll inspect the importer and the shared pyLoad client, then add duplicate checks against both the queue and collector.
>
> <details><summary>Explored a file, 4 searches, 3 lists, ran 3 commands, searched the web</summary>
>
> - Ran `git status --short; rg --files --hidden -g 'AGENTS.md' -g '*release_importer*' -g 'pyload_client.py' -g '*pyproject*' -g '! .git'`
>
> <details><summary>Explored a file, a search, 2 lists</summary>
>
> - Searched for `pyload|^def |^import |^from ` in `myboerse_release_importer.py`
> - Read `./src/pyload-qt/src/pyload_qt/pyload_client.py`
> - Listed files
> - Listed files in `pyload_qt`
>
> </details>
>
> - Ran `sed -n '45,80p;490,524p;875,1070p;1080,1255p' myboerse_release_importer.py
> cat requirements.txt shell.nix .gitmodules
> rg -n 'get_queue|get_collector|add_package\(|csrf_token|username' src/pyload-qt/src/pyload_qt/{pyload_qt,pyload_remove_duplicate_packages}.py
> git ls-files -s src/pyload-qt
> ls -la .agents`
>
> - Ran `cat src/pyload-qt/src/pyload_qt/pyload_remove_duplicate_packages.py
> rg -n 'add_package|get_queue|get_collector|requests|sys.path' myboerse_release_importer.py src/pyload-qt
> ls src; command -v python; python -c 'import PySide6'`
>
> Searched the web for `'def add_package' in https://raw.githubusercontent.com/pyload/pyload/develop/src/pyload/core/api/__init__.py`
>
> Searched the web for `'def set_package_data'`
>
> Searched the web for `'password' in https://raw.githubusercontent.com/pyload/pyload/develop/src/pyload/plugins/addons/ClickNLoad.py`
>
> <details><summary>Explored 3 searches, a list</summary>
>
> - Listed files in `store`
> - Searched for `pyside6`
> - Searched for `9666|release_importer|pyload-url` in `readme.md`
> - Searched for `args.timeout` in `myboerse_release_importer.py`
>
> </details>
>
> </details>
>
> The examples differ by forum tags, thread IDs, and audiobook suffixes. I’ll normalize those before comparing names, and check for matches before decrypting Filecrypt links.
>
> <details><summary>Edited a file, ran 5 commands</summary>
>
> - Ran `python - <<'PY'
> from pathlib import Path
> p = Path("myboerse_release_importer.py")
> s = p.read_text().replace("import requests\n", "")
> a = s.index("def submit_links_to_pyload(")
> b = s.index("@dataclass(frozen=True)", a)
> s = s[:a] + '''def normalize_package_name(name: str) -> str:
>     name = unicodedata.normalize("NFC", name).casefold().strip()
>     name = re.sub(r"^(?:\\[[^\\[\\]]+\\]\\s+)+", "", name)
>     name = re.sub(r"\\s+\\(t[0-9]+\\)$", "", name)
>     name = re.sub(r"\\s+\\((?:ungekürzt\\)|un)$", "", name)
>     return " ".join(name.split())
>
>
> class PyLoadImportSession:
>     def __init__(self, base_url: str, timeout: float):
>         from PySide6.QtCore import QCoreApplication
>         from pyload_qt.pyload_client import PyLoadClient
>
>         self.app = QCoreApplication.instance() or QCoreApplication([sys.argv[0]])
>         self.client = PyLoadClient()
>         self.client.base_url = base_url.rstrip("/")
>         self.timeout = timeout
>
>         if not self.request(self.client._get_csrf_token):
>             raise RuntimeError("Could not get a pyLoad CSRF token")
>         if self.request(
>             self.client.login,
>             username=os.environ.get("PYLOAD_USERNAME", "pyload"),
>             password=[REDACTED_SECRET]"PYLOAD_PASSWORD", "pyload"),
>         ) is not True:
>             raise RuntimeError("Could not log in to pyLoad")
>
>         self.packages: dict[str, str] = {}
>         for method in (self.client.get_queue, self.client.get_collector):
>             packages = self.request(method)
>             if not isinstance(packages, list):
>                 raise RuntimeError(f"Unexpected response from {method.__name__}")
>             for package in packages:
>                 self.packages.setdefault(normalize_package_name(package["name"]), package["name"])
>
>     def request(self, method, **kwargs):
>         from PySide6.QtCore import QEventLoop, QTimer
>         from PySide6.QtNetwork import QNetworkReply
>
>         loop = QEventLoop()
>         result = []
>
>         def receive(data):
>             result.append(data)
>             loop.quit()
>
>         timer = QTimer()
>         timer.setSingleShot(True)
>         timer.timeout.connect(loop.quit)
>         timer.start(int(self.timeout * 1000))
>         method(receive, **kwargs)
>         if not result:
>             loop.exec()
>         timer.stop()
>
>         if not result:
>             raise RuntimeError(f"{method.__name__} timed out")
>         if isinstance(result[0], QNetworkReply.NetworkError):
>             raise RuntimeError(f"{method.__name__} failed ({result[0].name})")
>         return result[0]
>
>     def has_duplicate(self, package: str) -> bool:
>         existing = self.packages.get(normalize_package_name(package))
>         if existing is None:
>             return False
>         LOG.info("Skipping %s: already in pyLoad as %s", package, existing)
>         return True
>
>     def add_package(self, name: str, links: list[str], password: str | None) -> str:
>         # The shared client form-encodes POST parameters. pyLoad parses them as literals.
>         package_id = self.request(self.client.add_package, name=repr(name), links=repr(links), dest=0)
>         if type(package_id) is not int or package_id < 0:
>             raise RuntimeError(f"Unexpected response from add_package: {package_id!r}")
>         self.packages[normalize_package_name(name)] = name
>         if password:
>             result = self.request(
>                 self.client.set_package_data,
>                 package_id=package_id,
>                 data=repr({"password": password}),
>             )
>             if result is not None:
>                 raise RuntimeError(f"Could not set the password on pyLoad package {package_id}")
>         return str(package_id)
>
>
> ''' + s[b:]
> s = s.replace('from filecrypt_scraper import decrypt_packages, unique', 'from filecrypt_scraper import decrypt_packages, unique\n\nsys.path.insert(0, str(Path(__file__).resolve().parent / "src/pyload-qt/src"))')
> s = s.replace('        urls: list[str],\n        args,', '        urls: list[str],\n        pyload: PyLoadImportSession,\n        args,')
> s = s.replace('    urls = [url for url in unique(urls) if is_rapidgator_download(url)]', '    if pyload.has_duplicate(release.package_name):\n        return\n\n    urls = [url for url in unique(urls) if is_rapidgator_download(url)]')
> a = s.index("    response = submit_links_to_pyload(")
> b = s.index("    append_history", a)
> s = s[:a] + '    response = pyload.add_package(release.package_name, urls, args.passwords)\n\n' + s[b:]
> s = s.replace('        releases: list[Release],\n        args,\n        history_path:', '        releases: list[Release],\n        pyload: PyLoadImportSession,\n        args,\n        history_path:')
> s = s.replace('            # print(f"release {release}"); sys.exit() # debug\n', '            if pyload.has_duplicate(release.package_name):\n                continue\n')
> s = s.replace('state["urls"],\n                    args,', 'state["urls"],\n                    pyload,\n                    args,').replace('state["urls"],\n                        args,', 'state["urls"],\n                        pyload,\n                        args,')
> s = s.replace('p.add_argument("--pyload-url", default="http://localhost:9666")', '''p.add_argument(
>         "--pyload-url",
>         default="http://localhost:8000",
>         help="pyLoad Web UI URL. Set credentials via PYLOAD_USERNAME and PYLOAD_PASSWORD.",
>     )''')
> a = s.index("    r'''\n    # Stage 4:")
> b = s.index("    failures = process_releases(", a)
> s = s[:a] + '''    if not pending:
>         return 0
>
>     try:
>         pyload = PyLoadImportSession(args.pyload_url, args.timeout)
>     except (ImportError, RuntimeError, KeyError, TypeError) as error:
>         LOG.error("Could not load pyLoad packages: %s", error)
>         return 1
>
> ''' + s[b:]
> s = s.replace('        pending,\n        args,', '        pending,\n        pyload,\n        args,')
> p.write_text(s)
> PY
> git diff --check
> rg -n 'pyside|PySide' src/pyload-qt --glob '*.nix' --glob '*requirements*'
> ls /nix/store | rg 'python3.14-pyside6-[0-9]+[^.]*$|python3.14-pyside6' | head -25`
> - Ran `ls /nix/store | rg 'pyside6-6\.' | head -25
> python -B myboerse_release_importer.py --help >/dev/null
> git diff --stat
> rg -n 'PyLoadImportSession|pyload,|normalize_package_name' myboerse_release_importer.py
> for f in ../../../AGENTS.md ../../AGENTS.md ../AGENTS.md AGENTS.md; do if test -f "$f"; then cat "$f"; fi; done`
> - Ran `find /nix/store/{40f4sfx9mnyxv4q5kwivlwsd6bb87jr9,ik0fl8l7j13zx0lzc5b0lqnixmb5x17y}-pyside6-6.11.1 -name PySide6 -o -name '*shiboken*'
> cat src/pyload-qt/shell.nix
> ls /nix/store | rg 'shiboken6-[0-9].*' | head -20`
> - Wrote `./shell.nix` (+1 -0)
> - Ran `PYTHONPATH=/nix/store/40f4sfx9mnyxv4q5kwivlwsd6bb87jr9-pyside6-6.11.1/lib/python3.14/site-packages:/nix/store/8hf7ck42vc3xq2gzw94f9wkswm77fs1q-shiboken6-6.11.1/lib/python3.14/site-packages python -B -c 'from PySide6.QtCore import QCoreApplication; from PySide6.QtNetwork import QNetworkAccessManager'
> git diff --check`
> - Ran `PYTHONPATH=/nix/store/40f4sfx9mnyxv4q5kwivlwsd6bb87jr9-pyside6-6.11.1/lib/python3.14/site-packages:/nix/store/8hf7ck42vc3xq2gzw94f9wkswm77fs1q-shiboken6-6.11.1/lib/python3.14/site-packages python -B - <<'PY'
> import ast
> import json
> from pathlib import Path
> from tempfile import TemporaryDirectory
> from types import SimpleNamespace
> from urllib.parse import parse_qs
>
> import myboerse_release_importer as importer
> from pyload_qt import pyload_client
> from PySide6.QtCore import QByteArray, QTimer
> from PySide6.QtNetwork import QNetworkReply
>
> pairs = [
>     ("[Sachbuch] Remo H. Largo - Kinderjahre (ungekürzt) (t5598975)", "Remo H. Largo - Kinderjahre"),
>     ("[Sachbuch] Richard David Precht - Künstliche Intelligenz und der Sinn des Lebens - Ein Essay (un (t5892074)", "Richard David Precht - Künstliche Intelligenz und der Sinn des Lebens - Ein Essay (un"),
>     ("[Sachbuch] Martin Suter & Benjamin von Stuckrad-Barre - Alle sind so ernst geworden (Ungekürzt) (t6363785)", "Martin Suter & Benjamin von Stuckrad-Barre - Alle sind so ernst geworden"),
>     ("[Sachbuch] Svenja Reidelbach - Kein Ziel ist das Ziel (t6985843)", "Svenja Reidelbach - Kein Ziel ist das Ziel"),
> ]
> assert all(importer.normalize_package_name(a) == importer.normalize_package_name(b) for a, b in pairs)
> assert importer.normalize_package_name("Series (2024)") != importer.normalize_package_name("Series (2025)")
>
> calls = []
> class Manager:
>     def reply(self, request, fields=None):
>         path = request.url().path()
>         calls.append(path)
>         if path == "/login":
>             body = '<meta name="csrf-token" content="token">' if fields is None else '<title>pyLoad - Dashboard</title>'
>         elif path in ("/api/get_queue", "/api/get_collector"):
>             body = json.dumps([{"name": name} for _, name in pairs[:2 if path.endswith("queue") else 4]])
>         elif path == "/api/add_package":
>             assert ast.literal_eval(fields["name"][0]) == "New title (t1)"
>             assert ast.literal_eval(fields["links"][0]) == ["https://rapidgator.net/file/abcdef"]
>             assert fields["dest"] == ["0"]
>             body = "42"
>         elif path == "/api/set_package_data":
>             assert ast.literal_eval(fields["data"][0]) == {"password": 'a"b'}
>             body = "null"
>         else:
>             raise AssertionError(path)
>         return SimpleNamespace(
>             finished=SimpleNamespace(connect=lambda callback: QTimer.singleShot(0, callback)),
>             error=lambda: QNetworkReply.NoError,
>             readAll=lambda: QByteArray(body.encode()),
>             deleteLater=lambda: None,
>         )
>     def get(self, request):
>         return self.reply(request)
>     def post(self, request, data):
>         return self.reply(request, parse_qs(data.decode()))
>
> pyload_client.QNetworkAccessManager = Manager
> session = importer.PyLoadImportSession("http://localhost:8000", 2)
> assert all(session.has_duplicate(name) for name, _ in pairs)
> with TemporaryDirectory() as tmp:
>     history = {}
>     history_path = Path(tmp) / "history.jsonl"
>     args = SimpleNamespace(cache_db=Path(tmp) / "cache.sqlite3", passwords='a"b')
>     url = "https://rapidgator.net/file/abcdef"
>     releases = [
>         importer.Release("", 3, pairs[-1][1], "", ["https://filecrypt.cc/Container/test"]),
>         importer.Release("", 1, "New title", "", [], direct_links=[url]),
>         importer.Release("", 2, "[Tag] New title", "", [], direct_links=[url]),
>     ]
>     assert importer.process_releases(releases, session, args, history_path, history) == 0
>     assert set(history) == {"t1"}
>     assert json.loads(history_path.read_text())["pyload_response"] == "42"
> assert calls == ["/login", "/login", "/api/get_queue", "/api/get_collector", "/api/add_package", "/api/set_package_data"]
> print("All four name pairs, duplicate skips, submission, password, and history passed.")
> PY
> git diff --check`
>
> </details>
</details>

Updated [myboerse_release_importer.py](./myboerse_release_importer.py) to use the shared pyLoad client for requests. It reads both `get_queue` and `get_collector` before importing and skips matches before decrypting Filecrypt links. Packages added earlier in the same run also count as duplicates.

All four example pairs matched in a mocked API test. The test also verified that a new package was submitted once, its password was set, and its submission was recorded in history. A live pyLoad server was not tested.

`--pyload-url` now defaults to `http://localhost:8000`, the Web UI port. Set `PYLOAD_USERNAME` and `PYLOAD_PASSWORD` if your credentials differ from `pyload` / `pyload`.

> ok, but this filtering should be a bit more verbose.
>
> currently the script shows this output:
> ```
> 2026-11-28 18:49:20,017 INFO Parsed 279 releases.
> 2026-11-28 18:49:20,017 INFO Loaded 0 unique movies from 0 files
> 2026-11-28 18:49:20,017 INFO Loaded 0 unique movies from 0 files
> 2026-11-28 18:49:20,018 INFO Movie filters: wanted=0, unwanted=0
> filter_releases: 279 releases remain after filtering by wanted and unwanted movies
> 2026-11-28 18:49:20,018 INFO Movie filtering: 279 -> 279 releases
> 2026-11-28 18:49:20,018 INFO 279 releases remain after filtering.
> 2026-11-28 18:49:20,020 INFO 0 releases not in submission history.
> ```
>
> the script should also print a short message, to explain how many releases have been filtered by this "remove duplicate packages" filter

<details><summary>2 previous messages</summary>

> I’ll add a count for releases skipped as pyLoad duplicates, including a zero-count message when submission history leaves no candidates.
>
> <details><summary>Edited a file, ran 2 commands</summary>
>
> - Wrote `./myboerse_release_importer.py` (+4 -0)
> - Ran `git diff --check
> python -B - <<'PY'
> import contextlib
> import io
> import sys
> from unittest.mock import patch
> import myboerse_release_importer as importer
>
> release = importer.Release("", 42, "Book", "", [])
> for history, expected in [
>     ({release.key: {}}, "skipped 0 releases (no pending releases)"),
>     ({}, "skipped 1 releases"),
> ]:
>     session = importer.PyLoadImportSession.__new__(importer.PyLoadImportSession)
>     session.packages = {"book": "Book"}
>     session.skipped_duplicates = 0
>     with (
>         patch.object(sys, "argv", ["myboerse_release_importer.py", "--cache-db", ":memory:"]),
>         patch.object(importer, "parse_archive", return_value=[release]),
>         patch.object(importer, "filter_releases", return_value=[release]),
>         patch.object(importer, "load_history", return_value=history),
>         patch.object(importer, "PyLoadImportSession", return_value=session) as connect,
>         patch.object(importer.LOG, "info", wraps=importer.LOG.info) as log,
>         contextlib.redirect_stdout(io.StringIO()),
>     ):
>         assert importer.main() == 0
>         messages = [args[0] % args[1:] for args, _ in log.call_args_list]
>         assert any(expected in message for message in messages), messages
>         assert connect.called == (not history)
> print("Verified duplicate summaries for one match and no pending releases.")
> PY`
> - Wrote `./myboerse_release_importer.py` (+1 -1)
> - Ran `git diff --check`
>
> </details>
</details>

The importer now logs how many releases the pyLoad duplicate filter skipped. In your example, submission history leaves no candidates, so it prints:

```text
INFO pyLoad duplicate filter: skipped 0 releases (no pending releases).
```
