# setup your config file

If it doesn't exist on your computer, create ~/.ssh/config

## keychain support

Add `UseKeychain yes` to the config file for passwords to be used from the keychain so you don't have to keep typing them.

## Digital Ocean servers

Add an alias for the host you want to use. For example, gen1:

    Host gen1
        HostName gen1.rc2.io
        User root
        IdentityFile "~/.ssh/id_ed25519"

Then you connect with `ssh gen1`
