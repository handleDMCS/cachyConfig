# cachyConfig, branch windows-survey

Encrypted. With the password, inside a clone of the readable repo:

    curl -fL -o survey.enc https://raw.githubusercontent.com/handleDMCS/cachyConfig/windows-survey/vault.enc
    openssl enc -d -aes-256-cbc -pbkdf2 -md sha256 -iter 1000000 -in survey.enc -out survey.bundle
    git fetch survey.bundle windows-survey:windows-survey
