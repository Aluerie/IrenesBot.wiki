## Disclaimer

I would probably prefer if you don't run an instance of my bot. I wish you could invite it to your twitch channel instead, however, currently, I don't have ways to do that. And I'm honestly not a very good programmer. Nevertheless,

## Installation/Running Steps

0. Python `3.10` or higher is required.
1. Clone the repository with 
   
   ```ps1
   git clone https://github.com/Aluerie/AlueBot
   cd ./AlueBot
   ```
2. Set up venv with

    ```ps1
    python3 -m venv venv
    ```
3. Activate the venv with (for powershell-based terminal)

    ```ps1
    ./venv/Scripts/Activate.ps1
    ```
    Note: this step depends on your terminal and system, i.e. linux users use `source ./venv/bin/activate` here.

4. Install dependencies with
    ```ps1 
    python3 -m pip install -U -r requirements.txt
    ```
5. Rename-copy `config.example.py` with `cp config.example.py config.py` to make `config.py` file and fill out all the config parameters, credentials and passwords in it.

6. 

## Systemd

Myself, I use `systemd` for process managing. So I will leave the note for it. You can use anything you like though. But still, here is how to use `systemd` to run the bot. Or just use `python main.py` to run the bot locally. 

1. User `sudo nano /etc/systemd/system/aluebot.service` and paste the following text into it

```ini
[Unit]
Description=aluebot
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/home/ubuntu/AlueBot/
ExecStart=/home/ubuntu/AlueBot/venv/bin/python main.py
User=ubuntu
Restart=always

[Install]
WantedBy=multi-user.target
```
2. Daemon-reload the system 
```bash
sudo systemctl daemon-reload
```
3. Enable the service on the boot with 
```bash
sudo systemctl enable aluebot
```
4. Now cook-book for commands which are somewhat self-explanatory
```
sudo systemctl start aluebot
sudo systemctl restart aluebot
sudo systemctl stop aluebot
sudo systemctl status aluebot
sudo journalctl -u aluebot -e
```
