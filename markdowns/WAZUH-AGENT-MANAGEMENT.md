# MANAGING WAZUH AGENTS IN A DOCKER CONTAINER

1. Finding the container name:

    `sudo docker ps | grep manager`

    `docker ps`=> List all the docker processes and `grep manager` will only return the lines conatining the string manager

2. Listing the registered agents inside the manager container

    `sudo docker exec -it single-node-wazuh.manager-1 /var/ossec/bin/agent_control -l`

3. Managing the agents(adding, removing, extracting keys for agents, listing)

    `sudo docker exec -it single-node-wazuh.manager-1 /var/ossec/bin/manage_agents`


## Keeping an agent from connecting or deleting it

1. Stop wazuh-agent services from the agent side

    `sudo systemctl stop wazuh-agent`

2. Uniunstalling and deleting All Wazuh Files

    ```sudo apt remove wazuh-agent -y
    sudo rm -rf /var/ossec
    sudo rm -f /etc/systemd/system/wazuh-agent.service
    sudo systemctl daemon-reload
    ```

3. Making sure that there is nothing left

    ```
    sudo rm -f /etc/ossec-init.conf
    sudo rm -rf /etc/ssl/*wazuh*
    ```

4. Final but not least

    `which wazuh-agent` => should return nothing

    `ls /var/ossec` => should say "No such file or directory"


## Copying file inside or outside the docker

While working inside the conatainer we have seen that we were not able to use some commands so below are some steps to copy, configure or edit, copy back and then copy back

1. Copy the file from container to host

   `docker cp single-node-wazuh.manager-1:/var/ossec/etc/rules/local_rules.xml ./local_rules.xml`

    The above command will copy local_rules.xml file into the working directory

2. Editing a file locally:

    `nano local_rules.xml`

3. Copy back the file, after editing

    `docker cp ./local_rules.xml single-node-wazuh.manager-1:/var/ossec/rules/local_rules.xml`

4. After copying, Restart the Manager Service
    
    `docker exec -it single-node-wazuh.manager-1 /var/ossec/bin/wazuh-control restart`

    or

    `docker restart [container name]` in our case `single-node-wazuh.manager-1`
