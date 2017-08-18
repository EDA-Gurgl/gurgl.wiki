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

2. Install libsodium manually - [Instructions here](https://github.com/jedisct1/libsodium)
```
sudo apt-get update
sudo apt install libsodium-dev
```

3. Run `npm install` as per normal