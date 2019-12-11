**Note:** You can find all the scripts in [scripts branch](https://github.com/CareyLabVT/FLARE/tree/scripts).

**Description:** The `noaa-git.sh` downloads NOAA forecasts for three different geographical locations running R scripts and push the outputs to the GitHub.

0- Run `noaa-git.sh` on your Ubuntu 18.04 Linux machine.
  - You need to modify the paths to make it work on your side.
  - If you don't have access to push to the remote repos, create your personal repositories on your GitHub account and use them instead.
  - Feel free to modify the scripts and improve them.

1- Containerize it! (v.1.0): Suppose the local repositories and scripts are all in a single container.

2- Containerize it! (v1.1): Suppose the local repositories are in a separate volume outside the container.