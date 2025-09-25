# playground-psychopy

## Notes on installing psychopy on Debian 12

```
Install debian packages
	sudo apt-get install libwebkitgtk libgtk-3-dev build-essential portaudio19-dev libsndfile1-dev libportmidi-dev

Build wxWidgets 3.2.7
	git clone --branch v3.2.7 --depth 1 https://github.com/wxWidgets/wxWidgets.git wxWidgets3.2.7
	cd wxWidgets3.2.7/
	git submodule update --init
	mkdir build-gtk
	cd build-gtk/
	../configure --prefix=/opt/wx/3.2.7 --with-gtk=3 --enable-unicode --enable-debug
	sudo make install

Setup a python 3.10 environment
	pyenv install 3.10
	mkdir myproject
	cd myproject
	uv init . --python=python3.10
	uv sync
	uv add pip
	which pip
	pip install setuptools

Build wxPython wheel
	pip download wxPython
	tar xzf wxPython-4.2.3.tar.gz
	cd wxPython-4.2.3/
	export WX_CONFIG_NAME=/opt/wx/3.2.7/bin/wx-config # check if its not WX_CONFIG instead
	export LD_LIBRARY_PATH=/opt/wx/3.2.7/lib:$LD_LIBRARY_PATH
	export WXRC=/opt/wx/3.2.7/bin/wxrc
	python setup.py bdist_wheel
	pip install dist/wxPython-4.2.3-cp310-cp310-linux_x86_64.whl
	pip install psychopy

To run it
	source .venv/bin/activate
	LD_LIBRARY_PATH=/opt/wx/3.2.7/lib psychopy
	# or ./run-psychopy.py
```
