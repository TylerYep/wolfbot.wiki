# Developer Commands
* For truly deterministic results during testing, run:
```
PYTHONHASHSEED=0 python main.py
```
Make sure const.py sets the random seed.

* Pylint entire directory using:
```
pylinta
find . -iname "*.py" | xargs pylint
find . -iname "*.py" ! -iname "*_test.py" | xargs pylint
```

* Pylint all test files using:
```
pylinta test
find . -iname "*_test.py" | xargs pylint
```

* Type-check the directory using Pyre-Check or mypy:
```
pyre check
mypy main.py
```

* Run all tests:
```
pytest -vv [-s to see print/logging output] [unit_test/ or integration_test/]
```

* Profiler:
```
python profile.py
```

* Coverage Testing
```
pytest --cov=src --cov-report=html unit_test/
```