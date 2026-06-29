# Authenticating SSH with a Public Key

## Prerequisites

- `ssh` and `openssl` installed
- A live Ubuntu server
- An SSH keypair, generate one with:

  ```sh
  ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_suhartanto -C "ryan"
  ```

## Guide

1. Connect to the server:

   ```sh
   ssh [-p <port>] root@<ip>
   ```

2. Create the `admin` group (matches Ubuntu's default `sudo` config):

   ```sh
   groupadd admin
   ```

3. Add your user and set a password:

   ```sh
   useradd -s /bin/bash -mG admin ryan
   passwd ryan
   ```

4. From the **client**, copy your public key over:

   ```sh
   ssh-copy-id -i ~/.ssh/id_ed25519_suhartanto.pub -p 8587 ryan@10.100.1.60
   ```

5. Harden the daemon, edit `/etc/ssh/sshd_config`:

   ```sh
   sudo vim /etc/ssh/sshd_config
   ```

   Uncomment the following:

   ```conf
   PasswordAuthentication no
   ```

6. Restart to apply:

   ```sh
   sudo systemctl restart sshd
   ```
