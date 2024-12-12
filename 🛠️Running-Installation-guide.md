## Disclaimer

I would probably prefer if you don't run an instance of my bot. I wish you could invite it to your twitch channel instead, however, currently, I don't have ways to do that. And I'm honestly not a very good programmer. Nevertheless,

## Installation/Running Steps

0. Python `3.12` or higher is required. Previous versions can work with some minimal code tweaking.
1. Clone the repository with 
   
   ```ps1
   git clone https://github.com/Aluerie/AlueBot
   mv /AlueBot /LueBot # for better glance value against my own AluBot project
   cd ./Irene_s_Bot
   ```
2. Set up venv with

    ```ps1
    python3 -m venv venv
    ```
3. Activate the venv with

    ```ps1
    ./venv/Scripts/Activate.ps1  # for powershell-based terminal
    source ./venv/bin/activate   # linux
    ```
    Note: as noted this step depends on your terminal and system

4. Install dependencies with
    ```ps1 
    python3 -m pip install -U -r requirements.txt
    ```
5. Rename-copy `config.example.py` with `cp config.example.py config.py` to make `config.py` file and fill out all the config parameters, credentials and passwords in it.

6. Run the bot with `py __main__.py`.

## Systemd

Myself, I use `systemd` for process managing. So I will leave the note for it. You can use anything you like though. But still, here is how to use `systemd` to run the bot. Or just use `python __main__.py` to run the bot locally. 

1. Use `sudo nano /etc/systemd/system/irenesbot.service` and paste the following text into it

```ini
[Unit]
Description=irenesbot
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/home/ubuntu/Irene_s_Bot/
ExecStart=/home/ubuntu/Irene_s_Bot/venv/bin/python3.12 __main__.py
User=ubuntu
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```
2. Daemon-reload the system 
```bash
sudo systemctl daemon-reload
```
3. Enable the service on the boot with 
```bash
sudo systemctl enable irenesbot
```
4. Now cook-book for commands which are somewhat self-explanatory
```
sudo systemctl start irenesbot
sudo systemctl restart irenesbot
sudo systemctl stop irenesbot
sudo systemctl status irenesbot
sudo journalctl -u irenesbot -e
```
