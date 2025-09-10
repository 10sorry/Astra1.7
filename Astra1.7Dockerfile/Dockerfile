FROM miklezzzz/astra1.7:se

RUN echo "[INFO] Создаю пользователя boss..." && \
    useradd -m -s /bin/bash boss && \
    echo "boss:3371" | chpasswd && \
    echo "root:3371" | chpasswd && \
    echo "[OK] Пользователь boss c паролем 3371 создан."

# (2) Настройка локали
RUN echo "[INFO] Настраиваю русскую локаль..." && \
    echo "ru_RU.UTF-8 UTF-8" > /etc/locale.gen && \
    locale-gen && \
    echo "LANG=ru_RU.UTF-8" > /etc/locale.conf && \
    echo "[OK] Локаль настроена."

ENV LANG=ru_RU.UTF-8 \
    LANGUAGE=ru_RU:ru \
    LC_ALL=ru_RU.UTF-8

# (3) Добавляем репозитории
RUN echo "[INFO] Добавляю репозитории Astra Linux..." && \
    echo "deb http://dl.astralinux.ru/astra/stable/1.7_x86-64/repository-main/     1.7_x86-64 main contrib non-free" > /etc/apt/sources.list && \
    echo "deb http://dl.astralinux.ru/astra/stable/1.7_x86-64/repository-update/   1.7_x86-64 main contrib non-free" >> /etc/apt/sources.list && \
    echo "deb http://dl.astralinux.ru/astra/stable/1.7_x86-64/repository-base/     1.7_x86-64 main contrib non-free" >> /etc/apt/sources.list && \
    echo "deb http://dl.astralinux.ru/astra/stable/1.7_x86-64/repository-extended/ 1.7_x86-64 main contrib non-free" >> /etc/apt/sources.list && \
    echo "deb http://dl.astralinux.ru/astra/stable/1.7_x86-64/repository-extended/ 1.7_x86-64 astra-ce" >> /etc/apt/sources.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates apt-transport-https && \
    sed -i 's|http://|https://|g' /etc/apt/sources.list && \
    rm -rf /var/lib/apt/lists/* && \
    echo "[OK] Репозитории настроены."

# (4) Устанавливаем базовые утилиты
RUN echo "[INFO] Устанавливаю базовые пакеты..." && \
    export DEBIAN_FRONTEND=noninteractive && \
    apt-get update && \
    apt-get install -y -o Dpkg::Options::=--force-confold --no-install-recommends \
        zsh wget git curl build-essential firefox sudo cmake gdb \
        qt5-default qtcreator qtbase5-dev qtbase5-dev-tools qttools5-dev qttools5-dev-tools \
        qtmultimedia5-dev libqt5svg5-dev libqt5serialport5-dev protobuf-compiler \
        libqt5sql5-psql postgresql libxcb-cursor0 libsecret-1-0 libsecret-1-dev \
	ninja-build gettext libtool libtool-bin autoconf automake g++ pkg-config unzip curl doxygen \
	libgl1 libegl1 libglu1-mesa mesa-utils && \
    echo "boss ALL=(ALL) ALL" > /etc/sudoers.d/boss && \
    chmod 0440 /etc/sudoers.d/boss && \
    rm -rf /var/lib/apt/lists/* && \
    echo "[OK] Базовые пакеты и Qt5 установлены."


# (4.1) Установка Qt Creator 17.0.1 и Neovim Nightly
USER root
WORKDIR /opt


USER boss
WORKDIR /home/boss

# Qt Creator 17.0.1
RUN wget -O qt-creator.run https://download.qt.io/official_releases/qtcreator/17.0/17.0.1/qt-creator-opensource-linux-x86_64-17.0.1.run

# Neovim (nightly x86_64)
RUN wget -O nvim.appimage https://github.com/neovim/neovim/releases/download/nightly/nvim-linux-x86_64.appimage

# --- Сборка Neovim из исходников ---
RUN git clone https://github.com/neovim/neovim.git && \
    cd neovim && \
    git checkout nightly && \
    make CMAKE_BUILD_TYPE=Release && \
    cmake --install build --prefix /home/boss/nvim-nightly

# (5) Устанавливаем Oh My Zsh под пользователем boss
USER boss
WORKDIR /home/boss
RUN echo "[INFO] Устанавливаю Oh My Zsh..." && \
    sh -c "$(wget https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh -O -)" "" --unattended && \
    echo "[OK] Oh My Zsh установлен."

# (6) Стартовая команда
CMD ["/bin/zsh"]
