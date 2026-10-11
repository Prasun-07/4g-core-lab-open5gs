# Setup

Package sources and versions change over time. If a command fails, check the current Open5GS quickstart and the
srsRAN 4G documentation.

## Environment

| Component | Version |
|---|---|
| Host | Windows with WSL2 |
| Linux | Ubuntu 22.04.5 (jammy), WSL2 kernel 6.6.x, systemd enabled |
| Core | Open5GS v2.8.0 |
| RAN and UE | srsRAN 4G 25.10.0, ZMQ virtual radio |
| Database | MongoDB 8.0 |
| Tools | tcpdump, tshark 3.6.2 |

Hardware used: 12 threads, about 7.6 GB RAM available to WSL.

## 1. WSL2 and Ubuntu 22.04

```powershell
wsl --install -d Ubuntu-22.04
```

Check the kernel features this lab needs (inside Ubuntu):

```bash
ps -p 1 -o comm=                                  # systemd
sudo apt update && sudo apt install -y lksctp-tools
sudo modprobe sctp && echo "SCTP loaded"
cat /proc/net/protocols | grep -i sctp            # SCTP lines present
ls -l /dev/net/tun                                # TUN device present
sudo ip netns add testns && echo OK && sudo ip netns del testns
```

## 2. MongoDB and Open5GS

```bash
sudo apt install -y gnupg curl
curl -fsSL https://pgp.mongodb.com/server-8.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
sudo apt update && sudo apt install -y mongodb-org
sudo systemctl enable --now mongod

sudo apt install -y software-properties-common
sudo add-apt-repository ppa:open5gs/latest
sudo apt update && sudo apt install -y open5gs
```

WebUI (port 9999, default login admin / 1423):

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
curl -fsSL https://open5gs.org/open5gs/assets/webui/install | sudo -E bash -
```

Verify: the services open5gs-mmed, hssd, sgwcd, sgwud, smfd, upfd and pcrfd are active, the `ogstun` interface
has 10.45.0.1/16, and the MME listens on SCTP 127.0.0.2:36412.

## 3. Core configuration

Edit `/etc/open5gs/mme.yaml` and set the PLMN to MCC 001 / MNC 01 in both the `gummei` and the `tai` sections
(`tac: 1`). Then restart the MME and enable NAT for the UE subnet:

```bash
sudo systemctl restart open5gs-mmed
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -s 10.45.0.0/16 ! -o ogstun -j MASQUERADE
```

Add the subscriber in the WebUI (test values only):

| Field | Value |
|---|---|
| IMSI | 001010123456780 |
| K | 00112233445566778899AABBCCDDEEFF |
| OPc | 63BFA50EE6523365FF14C1F45F88737D |
| APN | internet |

## 4. Build srsRAN 4G

```bash
sudo apt install -y build-essential cmake libfftw3-dev libmbedtls-dev libboost-program-options-dev libconfig++-dev libsctp-dev libzmq3-dev
git clone https://github.com/srsran/srsRAN_4G.git && cd srsRAN_4G
mkdir build && cd build && cmake ../
make -j2 && sudo make install && sudo ldconfig
srsran_install_configs.sh user --force     # run WITHOUT sudo so configs land in your home
```

`srsenb --version` should list `libsrsran_rf_zmq.so` as an active RF plugin.

## 5. eNB and UE configuration

The edited files are in `configs/`. Summary of the changes from the defaults:

`enb.conf`
- `mcc = 001`, `mnc = 01`
- `mme_addr = 127.0.0.2`, `gtp_bind_addr` and `s1c_bind_addr = 127.0.1.1`
- `device_name = zmq`, `device_args = fail_on_disconnect=true,tx_port=tcp://*:2000,rx_port=tcp://localhost:2001,id=enb,base_srate=23.04e6`
- `sib_config`, `rr_config` and `rb_config` set to absolute paths (see Troubleshooting)

`rr.conf`
- `tac = 0x0001;` in the `cell_list` entry, matching `tac: 1` in `mme.yaml`

`ue.conf`
- `device_name = zmq`, `device_args = tx_port=tcp://*:2001,rx_port=tcp://localhost:2000,id=ue,base_srate=23.04e6`
- `[rat.eutra]`: `dl_earfcn = 3350`, `nof_carriers = 1`
- `[usim]`: `mode = soft`, `algo = milenage`, the K, OPc and IMSI from step 3
- `[nas]`: `apn = internet`; `[gw]`: `netns = ue1`

## 6. Run

Restore the settings that reset after every WSL restart, then use one terminal per program:

```bash
sudo ./scripts/lab-up.sh        # sctp module, ip_forward, NAT rule, ue1 namespace, MME check

sudo tcpdump -i lo -w ~/attach.pcap 'not port 2000 and not port 2001'    # terminal 1
sudo srsenb ~/.config/srsran/enb.conf                                     # terminal 2
sudo srsue ~/.config/srsran/ue.conf                                       # terminal 3
```

Success is `Network attach successful. IP: 10.45.0.2` in the UE output. Then, in a fourth terminal:

```bash
sudo ip netns exec ue1 ip route add default via 10.45.0.1 dev tun_srsue
sudo ip netns exec ue1 ping -c 4 10.45.0.1
sudo ip netns exec ue1 ping -c 4 8.8.8.8
```

Stop in this order: UE, eNB, then tcpdump last (wait for the "packets captured" line so the file is complete).

## Troubleshooting notes

| Problem | Cause | Fix |
|---|---|---|
| eNB cannot open the ZMQ device, or connects to the wrong MME address | `sudo srsenb` with no path reads root's default config | Pass the path explicitly: `sudo srsenb ~/.config/srsran/enb.conf` |
| `Couldn't open sib.conf / rr.conf / rb.conf`, then S1 Setup Failure (unknown-PLMN) | Under sudo the eNB looked for those files in root's home and used the default TAC | Use absolute paths for the three files in `enb.conf` and set the TAC in `rr.conf` |
| `unrecognised option 'enb.tac'` | This srsRAN version has no `tac` in `enb.conf` | Set the TAC in `rr.conf` |
| `NR Standalone PHY requires a fixed RF sampling rate` | `nof_carriers = 0` under `[rat.eutra]` turns LTE off | Set it to 1 |
| `Failed to setup/configure GW interface` after a successful attach | The `ue1` network namespace does not exist | `sudo ip netns add ue1` before starting srsue |
| `Network is unreachable` when pinging from `ue1` | No default route in the namespace | Add the default route shown above |
| Capture grows to many GB, disk errors, `Bus error` in WSL | An unfiltered capture on `lo` records the ZMQ radio sample stream, which filled the drive holding the WSL disk | Always use the capture filter; keep the WSL distro on a drive with free space |
| `tshark` reports the file was cut short | The capture was still running | Stop tcpdump with Ctrl+C and wait for its summary line first |
