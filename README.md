# macOS Tests

Please see ``travis_tests.sh`` for an example of how to setup and run the tests.

Results are sensitive to the CPU and system libraries that may be installed on your Mac OS X computer.

All tests pass on macOS Golden Gate 27.0.1 on a Apple M2.

Trial run from a Homebrew Python 3.15 environment:

```
python3.15 -mvenv venv
source ./venv/bin/activate
pip install numpy mpmath scipy
pip install --target devsim_macos_arm64_2.13.0_abi3 devsim-2.13.0-cp39-abi3-macosx_15_0_arm64.whl
chmod u+x devsim_macos_arm64_2.13.0_abi3/devsim_data/testing/rundifftest.py
bash travis_tests.sh 2.13.0_abi3
```

Trial run from a Homebrew Python 3.15t environment:
```
python3.15t -mvenv venvt
source ./venvt/bin/activate
pip install numpy mpmath scipy
pip install --target devsim_macos_arm64_2.13.0_abi3t devsim-2.13.0-cp315-abi3t-macosx_15_0_arm64.whl
bash travis_tests.sh 2.13.0_abi3t
```

Note that the Homebrew version of the OpenBLAS is used as opposed to the system math libraries to enforce run to run numerical consistency.  Please check the generated `bin/devsim_py38` file for environment variables needed to get numerical consistency.
