## Disclaimer

I would probably prefer if you don't run an instance of my bot. I wish you could invite it to your twitch channel instead, however, currently, I don't have ways to do that. And I'm honestly not a very good programmer. Nevertheless,

## Installation/Running Steps

0. Python `3.12` or higher is required. Previous versions can work with some minimal code tweaking.
1. Clone the repository with 
   
   ```ps1
   git clone https://github.com/Aluerie/Irene_s_Bot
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

6. 

## Systemd

Myself, I use `systemd` for process managing. So I will leave the note for it. You can use anything you like though. But still, here is how to use `systemd` to run the bot. Or just use `python __main__.py` to run the bot locally. 

1. Use `sudo nano /etc/systemd/system/luebyt.service` (`luebyt` is a previous name of this repository, my vps still has it like that, #todo: rename it to `irenesbot`) and paste the following text into it

```ini
[Unit]
Description=luebyt
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/home/ubuntu/LueByt/
ExecStart=/home/ubuntu/LueByt/venv/bin/python3.12 __main__.py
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
sudo systemctl enable luebyt
```
4. Now cook-book for commands which are somewhat self-explanatory
```
sudo systemctl start luebyt
sudo systemctl restart luebyt
sudo systemctl stop luebyt
sudo systemctl status luebyt
sudo journalctl -u luebyt -e
```
