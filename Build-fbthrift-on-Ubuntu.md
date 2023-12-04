## Build fbthrift on Ubuntu 22.04

Test on [v2023.11.27.00](https://github.com/facebook/fbthrift/tree/v2023.11.06.00)

```bash
#!/usr/bin/env bash

<<'COMMENT'
sudo apt update
sudo apt upgrade -y
sudo apt --purge autoremove -y

sudo apt install -y git

# 1 GB RAM + 4 GB Swap space required
COMMENT

set -ex

### fbthrift

cd ~
git clone https://github.com/facebook/fbthrift && cd fbthrift
git checkout v2023.11.27.00

./build/fbcode_builder/getdeps.py install-system-deps --recursive fbthrift

sudo apt install -y build-essential
sudo apt install -y libssl-dev

./build/fbcode_builder/getdeps.py --allow-system-packages build fbthrift

ls /tmp/fbcode_builder_getdeps-ZrootZfbthriftZbuildZfbcode_builder-root/installed/fbthrift/bin/thrift1

sudo vim /usr/local/bin/thrift1
#!/usr/bin/env bash
/tmp/fbcode_builder_getdeps-ZrootZfbthriftZbuildZfbcode_builder-root/installed/fbthrift/bin/thrift1 -I ~/fbthrift $@

sudo chmod +x /usr/local/bin/thrift1
```
