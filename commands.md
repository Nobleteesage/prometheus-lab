# Prometheus Lab Commands

## Step 1 - Update packages
sudo apt update

## Step 2 - Create group
sudo groupadd --system prometheus

## Step 3 - Create user
sudo useradd --system --no-create-home --shell /bin/false --gid prometheus prometheus

## Step 4 - Create config directory
sudo mkdir /etc/prometheus

## Step 5 - Create data directory
sudo mkdir /var/lib/prometheus

## Step 6 - Download Prometheus
wget https://github.com/prometheus/prometheus/releases/download/v2.53.2/prometheus-2.53.2.linux-amd64.tar.gz

## Step 7 - Extract archive
tar xvf prometheus-2.53.2.linux-amd64.tar.gz

## Step 8 - Enter directory
cd prometheus-2.53.2.linux-amd64

## Step 9 - Move binaries
sudo mv prometheus promtool /usr/local/bin/

## Step 10 - Move consoles
sudo mv consoles/ console_libraries/ /etc/prometheus/

## Step 11 - Move config file
sudo mv prometheus.yml /etc/prometheus/

## Step 12 - Set binary ownership
sudo chown prometheus:prometheus /usr/local/bin/prometheus /usr/local/bin/promtool

## Step 13 - Set directory ownership
sudo chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus

## Step 14-15 - Create systemd service
sudo nano /etc/systemd/system/prometheus.service

## Step 16 - Reload systemd
sudo systemctl daemon-reload

## Step 17 - Start service
sudo systemctl start prometheus

## Step 18 - Enable on boot
sudo systemctl enable prometheus

## Step 19 - Check status
sudo systemctl status prometheus

## Step 20 - Verify port 9090
sudo ss -tlnp | grep 9090
