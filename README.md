# colcon_r2p2_esp32
Study for colcon build with R2P2-ESP32


## install colcon

```
sudo apt install python3-colcon-common-extensions
sudo apt install python3-vcstool
```

```
sudo apt update
sudo apt install -y python3-pip python3-venv

python3 -m pip install --user -U colcon-common-extensions vcstool

echo 'export PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

colcon --version
```

### clone repos

```
vcs import src < repos.yaml
```

## requried packages

ruby
