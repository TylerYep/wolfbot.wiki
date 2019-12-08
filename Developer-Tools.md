# Developer Commands

## Testing
* Run all tests:
```
pytest -vv [-s to see print/logging output] [unit_test/ or integration_test/]
```

* Coverage Testing
```
pytest --cov=src --cov-report=html unit_test/
```

* For truly deterministic results during testing, run:
```
PYTHONHASHSEED=0 python main.py
```
Make sure const.py sets the random seed.

## Static Type Checking
* Type-check the directory using Pyre-Check or mypy:
```
pyre check
```
```
mypy .
```

## Linting
* Pylint entire directory using:
```
pylinta
find . -iname "*.py" | xargs pylint
```

* Pylint include/exclude all test files using:
```
find . -iname "*.py" ! -iname "*_test.py" | xargs pylint
find . -iname "*_test.py" | xargs pylint
```

Also, check style guidelines using PyCodeStyle:
```
pycodestyle --show-source .
```

## Profiling
* Profiler:
```
python profile.py
```