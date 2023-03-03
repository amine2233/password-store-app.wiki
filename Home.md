Welcome to the PassApplication wiki!

# Setup `.password-store` folder

At the first lunch, the app will check if the folder `.password-store` inside your `$HOME` was created or not otherwise you will receive a failure when you will open `PassApplication`.

> If you are a `pass` [cli](https://www.passwordstore.org/) user and you setup the default folder on `$HOME/.password-store` all will be fine.

To avoid this issue, create a new `.password-store` folder on `$HOME` path

```bash
mkdir -p $HOME/.password-store
```

## Change the default folder

On `PassApplication` you can use an other path to store your password.

```bash
defaults write com.intech-consulting.PassApplication password_folder -string $HOME/Developer/personel/github/password-store
```

> ⚠️ You need restart `PassApplication` to change will be effective.

# Setup PGP keys

> ⚠️ If you are not using the PGP mecanism to crypt you password, the application will not work. 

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


