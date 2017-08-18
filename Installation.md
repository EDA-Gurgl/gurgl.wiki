# Ubuntu
## Requirements:
* Node / NPM

## Gotchas
Installing on Ubuntu can be a major. Here's the steps we've used to get it working (These destructions are a work in progress and may not 100% work):

1. Install libtool (if not already installed) - [Instructions here](https://www.howtoinstall.co/en/ubuntu/trusty/libtool)
```
sudo apt-get update
sudo apt-get install libtool
```

2. Install autotools and autoconf as per [this discussion](https://github.com/paixaop/node-sodium/issues/110)
```
sudo apt-get install autotools-dev
sudo apt-get install autoconf
```

3. Install libsodium manually - [Instructions here](https://github.com/jedisct1/libsodium)
```
sudo apt-get update
sudo apt install libsodium-dev
```

4. Run `npm install` as per normal