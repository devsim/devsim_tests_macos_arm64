# macOS Tests

Please see ``preinstall.sh`` for installing prerequisites from the Anaconda Python distribution.

Please see ``travis_tests.sh`` for an example of how to setup and run the tests.

Results are sensitive to the CPU and system libraries that may be installed on your Mac OS X computer.

All tests pass on macOS Sequoia 15.7.1 on a Apple M2.

Trial run from a Anaconda Python environment:

```
source preinstall.sh
pip install --target devsim_macos_arm64_2.12.0_abi3 devsim-2.12.0-cp39-abi3-macosx_15_0_arm64.whl
chmod u+x devsim_macos_arm64_2.12.0_abi3/devsim_data/testing/rundifftest.py
bash travis_tests.sh 2.12.0_abi3
```

Trial run for threading version using Homebrew python 3.15t.  Note that the test above is using openblas as part of the conda image.  The one below is using the system lapack.dylib, and is numerically inconsistent from run to run.
```
python3.15t -mvenv venvt
source ./venvt/bin/activate
pip install numpy
pip install --target devsim_macos_arm64_2.12.0_abi3t devsim-2.12.0-cp315-abi3t-macosx_15_0_arm64.whl
bash travis_tests.sh 2.12.0_abi3t
```

