Turtlebot tutorials: https://gitlab.eecs.umich.edu/mrobosub/mrobosub_turtlebot

Repository Readme: https://github.com/MRoboSub/mrobosub/blob/devel/README.md

<details>
<summary> As an alternative to Docker, you can use podman: </summary>

Install podman and podman-compose from [their website](https://podman.io/)  or with your package manager of choice

Navigate to your clone of this repo and run `podman compose up -d` to build the container

Use `podman container list --all` to find the container you just built

Use `podman start <container-id>` to start the container and `podman attach <container-id>` to get a shell in the container.
</details>