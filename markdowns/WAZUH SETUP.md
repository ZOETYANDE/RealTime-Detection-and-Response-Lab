# WAZUH-DOCKER DEPLOYEMENT(SINGLE-NODE)

## Prerequisites
* The system must have an __Ubuntu Server 22.04 LTS__ at least __6GB RAM__.

* Confirm the kernel version meets Docker’s
requirements `uname -r` should be __>=3.10__

* ___max_map_count___ on our host(Ubuntu server)
command: `sysctl -w vm.max_map_count=262144`

For the purpose of our lab we are going to deploy Wazuh on Doker. You can also see other [Installation alternatives](https://documentation.wazuh.com/current/deployment-options/index.html)


## Install Docker Engine

 1. Run the Docker installation script
    `curl -sSL https://get.docker.com/ | sh`
 
 2. Start the Docker Service
    `systemctl start docker`


## Install Docker Compose

 1. Download the Docker Compose binary:
    `curl -L "https://github.com/docker/compose/releases/download/v2.12.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
  
 2. Grant Execution permissions
    `chmod +x /usr/local/bin/docker-compose`

 3. Test the installation to ensure everything is fine
    `docker-compose --version`
  
    If necessary, symlink it into /usr/bin.
    `sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose`

## Deploying Wazuh via Docker (Single-Node)

Wazuh provides a Docker Compose stack for a single-node dployment(manager, indexer, and dashboard).

 1. Clone the wazuh Docker repository:
   `git clone https://github.com/wazuh/wazuh-docker.git -b v4.12.0`
   Then enter `cd wazuh-docker/single-node`

 2. Prepare the SSL/TLS certificates:
    Why the need of the certificates?: Wazuh Doscker requires the certificates to ensure inter-componenent communications(indexer, manager, dashboard). For a quicker start we are going to use the included certificate generator:

    `docker-compose -f generate-indexer-certs.yml run --rm generator`
 
 3. Navigate into the `wazuh/single-node/` directory and then run this command:

       `docker-compose up -d`

   This brings up the Wazuh manager, indexer, and kibana-based dashboard in detached mode

After Startup, the default dashboard credentials are `admin`|`SecretPassword`. You can change them later for security purpose.

To view the dashboard perfrom a `ip -brief a` and then copy the IP address and then copy it in a web browser on the Host Machine