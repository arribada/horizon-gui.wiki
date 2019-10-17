To interact with the Horizon tags, the GUI makes use of a set of Python tools.

1. Delete the existing `/tools/` folder:

```
cd ~
rm -rf tools/
```

2. Download new tool files using the method described in [Pushing files to the Pi](#pushing-files-to-the-pi) or by regaining internet connection and then pulling them from Github.

3. Install the tools:

```
sudo python setup.py install
```