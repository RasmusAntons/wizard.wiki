# Heroku

I'll describe the setup and maybe link the video

# Docker/Podman
The repository now contains a Dockerfile and a docker-compose.yml to run wizard as a container.
The guild id, access key and bot token need to be provided as environment variables at the first run, other settings can be set in the admin ui afterwards.

#### commands to build and push image on release
```bash
podman build -t docker.io/owlbot/wizard:1.0.6 -t docker.io/owlbot/wizard:latest .
podman login
podman push docker.io/owlbot/wizard:1.0.6
podman push docker.io/owlbot/wizard:latest
```

## Running the docker image directly
The following command can be used to run the current version of wizard in podman, running it in docker should be analogous. The `-p` option maps port 80 of the container to port 8000 on the host machine. The `-v` option mounts a `data` directory into the container, the `DATABASE_URL` environment variable tells it to open the database in that directory.
```bash
podman run -p 8000:80 -v data:/app/data \
    -e GUILD_ID=<guild-id> \
    -e ACCESS_KEY=<access-key> \
    -e BOT_TOKEN=<bot-token> \
    -e DATABASE_URL=sqlite:////app/data/db.sqlite \
    owlbot/wizard:latest
```
Alternatively the `docker-compose.yml` can be used, here the GUILD_ID, ACCESS_KEY and BOT_TOKEN need to be provided in a `.env` file.


# AWS ECS
The docker image can be hosted on Amazon ECS with Fargate or EC2.
At the moment I am not sure how expensive that would be. Amazon charges per hour of server use, here are the prices for [EC2](https://aws.amazon.com/ec2/pricing/) and [Fargate](https://aws.amazon.com/fargate/pricing/). EC2 hosting should be free for the first year.

I'll add a setup guide here.

Note (this took me too long to figure out): On aws you need to define a security role that allows inbound connections from all source IPs and use that instead of the default role.

## future topic: https
either additional nginx container or ssl directly through aiohttp, where do we get certificates? user input or letsencrypt?
