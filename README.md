# openssl-static
Build statically linked openssl for Windows, tracking the latest OpenSSL release.

The version is set in `openssl_version.yml`. Each release ships:

- `openssl-openssl-<ver>.exe`: the statically linked `openssl.exe`, built with *no-comp -no-zlib -no-zlib-dynamic*.
- `openssl-dll-<ver>.zip`: the `libcrypto` and `libssl` DLLs from a shared build.

OpenSSL 1.1.1 and 3.x builds were dropped as of OpenSSL 4.1.1. Releases up to `v2025.11.12` still have them.
