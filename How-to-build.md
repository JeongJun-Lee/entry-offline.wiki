# [Prerequisites]
1. Install Node.js

2. Install Nvm or N for managing multiple node versions
* For Mac: `sudo npm install --global n`
* For Win: Install it from `https://github.com/coreybutler/nvm-windows/releases`

3. Install Node 16.20.2 version by NVM or N
* For Mac: 
>sudo n 16.20.2

>sudo n => Select 16.20.2

* For Win: 
>nvm install 16.20.2

>nvm use 16.20.2


# [How to build]
1. Download source code
>git clone https://github.com/JeongJun-Lee/entry-offline.git

>cd entry-offline

2. Checkout the 2.1.x version branch
>git checkout 2.1.x_uz

3. Install build-tools (yarn, node-gyp)
* For Mac: `brew install yarn`
* For Win: `npm install -g yarn`


* For Mac: `yarn global add node-gyp`
* For Win(With admin privilege):  `choco install python visualstudio2022-workload-vctools -y`

> For more information, refer to https://github.com/nodejs/node-gyp#installation


4. Install packages for build
>yarn install 

5. Do dev-build
>yarn webpack:dev

6. Start the built App
>yarn start

If there is a Module loading error, Rebuild the module
>yarn rebuild

> For your detail Dev information, refer this [Doc](https://docs.playentry.org/)