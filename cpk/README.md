README for cpk


IMPORTANT

Edit /etc/cpk.conf and set cpk_repo_url to a repository for this system's
architecture (for example https://cpk.user.ninja/3.8/x86_64/). cpk refuses
packages built for another architecture, so with the wrong URL it installs
nothing.

Package aliases live in /etc/cpk/aliases; edit it if you need others.
