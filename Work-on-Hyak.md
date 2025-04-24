Hyak doc: https://hyak.uw.edu/docs/

* To access:
> ssh you_uw_id@klone.hyak.uw.edu

> 1

> finished duo

> to your home dir (only 10G storage, avoid storing here)


* Working Directory:
> cd /gscratch/stf<br />
> mkdir here<br />
> this would be your working directory

* Useful commands:
> hyakalloc (see the computing resource), sbatch (submit work), salloc (create interactive mode, needed if you want to 'work' on cluster)

* If you work on VsCode: they ban remote-ssh. For other IDEs, probably the same. You may need to use code-server (my method) to use VsCode, but only for editing, since it would be run in a container. Other operations should be done in a separate terminal. To do so:<br />
> official guideline: https://hyak.uw.edu/docs/tools/vsc-code-server<br />
> cd to your working directory (and) home dir<br />
> ln -s /mmfs1/sw/containers/code-server/code-server_4.89.0-39.sif code-server_4.89.0-39.sif<br />
> Now you can use the code-server container from your directory<br />
> wget https://hyak.uw.edu/files/code-server.job<br />
> Edit the job script (code-server.job) using nano or vim, you will find lines below:<br />
> \#SBATCH --partition=ckpt # update this line by the partition you want to use, can leave it without change<br />
> \#SBATCH --time=02:00:00 # update this line to change time limit, recommend setting it to be very high<br />
> \# Set home destination for code-server session\<br />
> CODER_HOME="/gscratch/scrubbed/UWNetID" # update this line to /gscratch/stf/your_name<br />
> \# Provide container file\<br />
> CODER_SIF="code-server_4.89.0-39.sif" # update this line if needed (no need if you follow this)<br />
> then, sbatch code-server.job, you will receive an job number, then cat code-server.job.jobnumber<br />
> open another terminal, following the command shown in code-server.job.jobnumber<br />
> to end the vscode connection session<br />
> ![截屏2025-04-24 下午12 56 36](https://github.com/user-attachments/assets/099dc7cd-0de1-48ac-b19c-86cee2150566)


