# cachyConfig

Encrypted. There is a page to read at <https://handledmcs.github.io/cachyConfig/>.

With the password, the whole repo:

    curl -fLO https://handledmcs.github.io/cachyConfig/vault.enc
    openssl enc -d -aes-256-cbc -pbkdf2 -md sha256 -iter 1000000 -in vault.enc -out repo.bundle
    git clone repo.bundle cachyConfig
