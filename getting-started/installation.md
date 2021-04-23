# Installation

## Ubuntu 20.04

### install

To install `dingo` on Ubuntu-20.04 run following commands:

```shell
curl -s https://api.github.com/repos/ujinjinjin/dingo/releases/latest \
                                 | grep "browser_download_url.*deb" \
                                 | cut -d '"' -f 4 \
                                 | wget -O dingo.deb -qi -
sudo dpkg --install dingo.deb
```

Then add `/usr/share/dingo` to the `$PATH` environment variable. Run following command to validate successful installation:

```shell
dingo --version
```

### uninstall

To uninstall `dingo` use:

```shell
sudo dpkg --remove dingo
```
