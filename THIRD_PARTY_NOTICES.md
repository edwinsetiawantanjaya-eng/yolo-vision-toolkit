# Third-Party Notices

YOLO Vision Toolkit is distributed under the GNU Affero General Public License
version 3.0. This file identifies important third-party components that are
installed, downloaded, or invoked by the setup scripts. Each component remains
subject to its own license and terms.

## Ultralytics

The desktop and web gateway training and inference flows use the
[Ultralytics](https://github.com/ultralytics/ultralytics) Python package and its
YOLO model assets. Ultralytics is licensed under the AGPL-3.0, with commercial
licensing also offered by Ultralytics. Review the license and current terms
before offering this toolkit as a hosted or commercial service.

The setup scripts download the package and model weights from external package
or model repositories at install or first-use time. This repository does not
redistribute those downloaded weights. Model names and availability are
controlled by the upstream project and can change independently of this
repository.

## X-AnyLabeling

`annotation-tool/` does not include X-AnyLabeling source code. Its setup script
installs the `x-anylabeling-cvhub` package from PyPI and launches the installed
application. X-AnyLabeling is maintained by CVHub520 and contributors and is
licensed under GPL-3.0. See the upstream project for its complete license,
copyright notices, and dependency notices:

<https://github.com/CVHub520/X-AnyLabeling>

## Python dependencies

The toolkit installs dependencies declared in:

- `vision-desktop/configuration/requirements.txt`
- `vision-web-gateway/configuration/requirements.txt`
- the `x-anylabeling-cvhub` package and its transitive dependencies

These packages are separate works. Their licenses and notices are supplied by
their respective distributions. The main dependencies include Ultralytics,
PyTorch, FastAPI, Uvicorn, PyYAML, psutil, python-multipart,
imageio-ffmpeg, NumPy, OpenCV, and Pillow. Check the installed environment
with your package manager before redistribution, and retain all required
notices.

## Microsoft Teams

The optional Teams notification feature sends an Adaptive Card payload to a
webhook URL configured by an administrator. It does not include Microsoft code.
Use of Microsoft Teams and its webhook endpoints is subject to Microsoft's
terms and service limits.

## No affiliation

Product and project names are used only to identify compatible software or
services. YOLO Vision Toolkit is not affiliated with, endorsed by, or sponsored
by Ultralytics, CVHub520, X-AnyLabeling, PyTorch, FastAPI, or Microsoft.
