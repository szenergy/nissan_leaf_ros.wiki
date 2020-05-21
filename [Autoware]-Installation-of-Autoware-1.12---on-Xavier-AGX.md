# Preliminaries

## Fix issues

### Camera calibration node
Refer to this issue: https://answers.ros.org/question/332086/error-when-building-package-of-calibration_publisher-while-installing-autoware/

In the node source, comment the following line:
```cpp
fs["DistModel"] >> DistModel;
```

# Installation
On a fresh system, following the official guide should be sufficient enough: https://gitlab.com/autowarefoundation/autoware.ai/autoware/-/wikis/Source-Build