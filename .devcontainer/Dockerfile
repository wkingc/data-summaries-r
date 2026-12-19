FROM rocker/r-ver:4.6.2

# System libraries for Hmisc, kableExtra, svglite and their dependencies.
RUN apt-get update && apt-get install -y --no-install-recommends \
        git openssh-client ripgrep sudo cmake libuv1-dev \
        libfontconfig1-dev libfreetype6-dev libfribidi-dev libharfbuzz-dev \
        libjpeg-dev libpng-dev libtiff-dev libxml2-dev fonts-dejavu-core \
    && rm -rf /var/lib/apt/lists/*

RUN /rocker_scripts/install_quarto.sh 1.10.18 && quarto --version

# Install editor tooling before VS Code starts, outside the project's renv library.
RUN install2.r --error --ncpus 4 languageserver \
    && Rscript -e 'loadNamespace("languageserver")'

RUN useradd --create-home --shell /bin/bash vscode \
    && echo 'vscode ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/vscode \
    && chmod 0440 /etc/sudoers.d/vscode
USER vscode
