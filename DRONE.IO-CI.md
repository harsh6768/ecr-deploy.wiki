HELLO FROM DRONE.IO CI

Run this command to run drone.io docker image into ec2 instance 



`docker run  --volume=/var/lib/drone:/data   --env=DRONE_GITHUB_CLIENT_ID=68b8ff4c5673   --env=DRONE_GITHUB_CLIENT_SECRET=32f9abf34b580fd69378b1046b0f6ad27747d9fb   --env=DRONE_RPC_SECRET=fddcace646e93914fbfc2b0574a11d7d   --env=DRONE_SERVER_HOST=EC2_INSTANCE_PUBLIC_IP   --env=DRONE_SERVER_PROTO=http   --publish=80:80   --publish=443:443   --restart=always   --detach=true   --name=drone   drone/drone:2`