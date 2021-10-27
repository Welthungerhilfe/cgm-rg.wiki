Guide to setup local development environment

1. Setup **cgm-api**.

    a. Clone the cgm-api repo

    `git clone git@github.com:Welthungerhilfe/cgm-api.git`

    b. Change Dir

    `cd cgm-api`

    c. Docker compose to setup local development environment

    `docker-compose up -d --build`

    Note:
    This may not be upto date steps to setup cgm-api. For latest docs, please refer https://github.com/Welthungerhilfe/cgm-api

    Other useful commands to debug cgm-api

    To tear down the environment run
    `docker-compose down`

    To view logs run `docker-compose logs --follow {service}` where service is a key under services in `docker-compose.yml`. For example:
    `docker-compose logs --follow api`

    The local database, blob storage and certificates are persisted in named docker volumes. These can be removed by hand with docker volume commands, but the easy way to get a clean slate is:
    `docker-compose down -v`
    where the -v flag removes all named volumes.


2. Insert the data in cgm-api using **cgm-ingestion-tool**

    a. Clone the repo

    `git clone git@github.com:Welthungerhilfe/cgm-ingestion-tool.git`

    b. Change dir

    `cd cgm-ingestion-tool/test_script`

    c. Create docker image

    `docker build --tag etlservice:1.0 --file ./Dockerfile .`

    d. Get the ip address of the local machine. (e.g. for Unix you can use: `ifconfig`) [help](https://stackoverflow.com/questions/8529181/which-terminal-command-to-get-just-ip-address-and-nothing-else)

    e. Use the IP address from the previous step and run the docker container to upload scans to cgm-api
    `docker run -it --rm --add-host="localhost:'YOUR IP ADDRESS'" --name etl_service_1_0 etlservice:1.0`


3. Setup **cgm-rg**

    a. Clone the repo 
    
    ```
    git clone git@github.com:Welthungerhilfe/cgm-rg.git
    cd cgm-rg
    git checkout main
    ```

    b. Build the cgm-rg image 
    
    `docker build --tag rgservice:1.0 --file ./Dockerfile .`

    c. Get the ip address of the local machine. Use below command for Unix
    
    `ifconfig` 

    d. Use the IP address from the previous step and Run the cgm-rg container to perform result generation
    
    `docker run -it -v $(pwd)/src:/app/src --rm --add-host="localhost:'YOUR IP ADDRESS'" --name rg_service_1_0 rgservice:1.0`


4. Setup **cgm-tagging-tool**

    a. Clone the repo
    
    `git clone git@github.com:Welthungerhilfe/cgm-tagging-tool.git`

    b. Change Dir

    `cd cgm-tagging-tool`

    c. Check the file .env.development. If VUE_APP_API_BASE_URL is localhost:8080, change it to below line

    `VUE_APP_API_BASE_URL=http://localhost:5001`

    d. Run the tagging api inside node docker image
    ```bash
    docker run -it -p 8080:8080 -w /home/node/app --rm -v $(pwd):/home/node/app node:latest bash
    ```

    Inside this container, please run:

    ```bash
    yarn
    yarn serve
    ```

    e. If successful, open the link http://localhost:8080/ to inspect the scans which have results