Welcome to the PassApplication wiki!

# Setup PGP keys

## Create a PGP key

> If you already have a pgp key you can go on next section

To create a pgp key you need have a gpg cli on your machine

```bash
brew install gnupg
```

To generate a new key

```bash
gpg --full-generate-key
```

## Setting up PGP key

Execute the following codes or equivalence to get ASCII-armored keys.

```bash
gpg --list-keys # to find the UUID key
gpg --export -a #UUID > key.pub # replace #UUID by yours key
gpg --export-secret-keys -a #UUID > key # replace #UUID by yours key
```

## Setting PGP on `PassApplication`

To setup the PGP with the application you need first copy content of files `key.pub` & `key` to put it on the app

To copy the content using the terminal

```bash
pbcopy < key.pub # to copy content or public key
pbcopy < key # to copy content or private key
```

Open `PassApplication` > Go on Settings > Select `Privacy` Tab

<img width="752" alt="PassApplication.Settings.Privacy" src="https://user-images.githubusercontent.com/404449/222721197-b11e1681-cfd4-4631-9735-b9abe8207ef2.png">

* Past the `key.pub` content on the `Public Key Field` 
* Past the `key` content on the `Private Key Field`
* Put you private key password on `Password Private Key`

# Setup Git


