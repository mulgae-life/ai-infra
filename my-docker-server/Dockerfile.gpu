# CUDA 13.4 는 호스트 드라이버 R615 이상 필요 (nvidia-smi 의 "CUDA Version" ≥ 13.4).
# 드라이버보다 새 CUDA 로 빌드하면 Numba/CuPy 가 런타임에 만든 PTX 를 드라이버가 못 읽는다
FROM nvidia/cuda:13.4.3-devel-ubuntu24.04

ENV DEBIAN_FRONTEND=noninteractive

# ============================================
# 시스템 패키지
# ============================================
RUN apt update && apt install -y \
    openssh-server sudo nano curl wget git \
    build-essential cmake \
    python3.12 python3-pip \
    htop tmux jq \
    bubblewrap \
    locales tzdata \
    && ln -sf /usr/bin/python3 /usr/bin/python \
    && ln -sf /usr/bin/pip3 /usr/bin/pip \
    && rm -rf /var/lib/apt/lists/*
RUN echo '[global]\nbreak-system-packages = true' > /etc/pip.conf

# ============================================
# 한글 로케일 + 서울 타임존
# ============================================
RUN locale-gen ko_KR.UTF-8 \
    && ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime
ENV LANG=ko_KR.UTF-8
ENV LC_ALL=ko_KR.UTF-8
# ENV는 docker exec에만 전달되고 sshd가 만드는 SSH 세션에는 넘어가지 않는다.
# LANG을 안 보내는 클라이언트(Termius 등)는 ASCII 로케일이 되어 tmux가 한글을 '_'로 그리므로
# sshd PAM이 읽는 /etc/default/locale에도 같은 값을 기록한다 (잘못된 값이면 빌드 실패)
RUN update-locale LANG="${LANG}"

# ============================================
# nvm + Node.js LTS
# ============================================
ENV NVM_DIR=/usr/local/nvm
RUN mkdir -p $NVM_DIR \
    && curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.8/install.sh | bash \
    && . $NVM_DIR/nvm.sh \
    && nvm install --lts \
    && nvm alias default lts/* \
    && ln -sf $(ls -td $NVM_DIR/versions/node/v* | head -1) $NVM_DIR/versions/node/default \
    && npm install -g npm@latest \
    && npm install -g pnpm yarn typescript
ENV PATH=$NVM_DIR/versions/node/default/bin:$PATH

# ============================================
# Python 패키지
# ============================================
# CUDA 13 대응: CuPy 는 cuda13x 휠, Numba 의 CUDA 지원은 numba-cuda 패키지(cu13)가 맡는다
# numpy<2.5: numba-cuda 0.30.4 가 NumPy 2.5 에서 제거된 np.row_stack 을 참조해 커널 컴파일이 실패한다
# Numba·CuPy 판본 고정: 연구 코드와 홈(~/.local)의 AI 의존성이 이 조합으로 검증됐다.
# 재빌드로 판이 말없이 바뀌지 않게 하고, 올릴 때는 홈 쪽과 함께 다시 검증한다
RUN pip install --no-cache-dir \
    "numpy<2.5" numba==0.68.0 "numba-cuda[cu13]==0.30.4" cupy-cuda13x==14.2.0 \
    matplotlib pytest ipython nvitop

# ============================================
# 사용자 생성 + 설정
# ============================================
ARG USERNAME=user
ARG UID=2000
ARG GID=2000
# 비밀번호는 빌드 비밀값(compose secrets: user_password ← .env PASSWORD)으로 받는다.
# ARG 로 받으면 값이 이미지 이력(docker history)에 평문으로 남는다
RUN --mount=type=secret,id=user_password,required=true \
    existing_user=$(getent passwd ${UID} | cut -d: -f1 || true); \
    [ -n "$existing_user" ] && userdel -r "$existing_user" || true; \
    existing_group=$(getent group ${GID} | cut -d: -f1 || true); \
    [ -n "$existing_group" ] && groupdel "$existing_group" || true; \
    groupadd -g ${GID} ${USERNAME} || true; \
    useradd -m -s /bin/bash -u ${UID} -g ${GID} ${USERNAME} \
    && echo "${USERNAME}:$(cat /run/secrets/user_password)" | chpasswd \
    && usermod -aG sudo ${USERNAME} \
    && su - ${USERNAME} -c "git config --global --add safe.directory /workspace && git config --global core.quotePath false" \
    && echo "set -g mouse on" > /home/${USERNAME}/.tmux.conf \
    && chown ${USERNAME}:${USERNAME} /home/${USERNAME}/.tmux.conf \
    && echo 'export NVM_DIR=/usr/local/nvm' >> /home/${USERNAME}/.bashrc \
    && echo '[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"' >> /home/${USERNAME}/.bashrc \
    && echo 'export PATH=/usr/local/cuda/bin:$PATH' >> /home/${USERNAME}/.bashrc \
    && echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> /home/${USERNAME}/.bashrc \
    && echo 'export PATH="$HOME/.local/bin:$PATH"' >> /home/${USERNAME}/.bashrc \
    && chown -R ${USERNAME}:${USERNAME} /usr/local/nvm

# ============================================
# Claude Code + OpenAI Codex
# ============================================
RUN su - ${USERNAME} -c "curl -fsSL https://claude.ai/install.sh | bash"
RUN su - ${USERNAME} -c ". /usr/local/nvm/nvm.sh && npm install -g @openai/codex"

# ============================================
# 추가 도구 (2026-09 컨테이너 안에서 수동 설치하던 것을 이미지에 고정)
# ============================================
# 문서/미디어 처리: pandoc·latexdiff(TeX), poppler-utils·qpdf(PDF), imagemagick·librsvg2-bin(이미지), ffmpeg
# 한글 폰트: pandoc HTML·imagemagick·rsvg 출력에서 한글이 네모로 깨지지 않도록 (dev 와 동일 패키지)
# GPU 모니터링: nvtop
# 오피스 문서 생성·변환: libreoffice(writer/calc/impress), 전역 npm docx·pptxgenjs·react 계열·sharp·playwright
#   (2026-10 컨테이너 안에서 수동 설치하던 것)
RUN apt update && apt install -y \
    ffmpeg imagemagick librsvg2-bin \
    pandoc latexdiff \
    poppler-utils qpdf \
    fonts-nanum fonts-noto-cjk \
    nvtop zip unzip \
    libreoffice-writer libreoffice-calc libreoffice-impress \
    && rm -rf /var/lib/apt/lists/*
RUN su - ${USERNAME} -c ". /usr/local/nvm/nvm.sh && npm install -g @google/gemini-cli"
RUN su - ${USERNAME} -c ". /usr/local/nvm/nvm.sh && npm install -g docx pptxgenjs react react-dom react-icons sharp playwright"

# 홈 디렉토리 초기 파일 백업 (bind mount 시 복원용)
RUN mkdir -p /etc/docker-home-init && cp -a /home/${USERNAME} /etc/docker-home-init/

# ============================================
# SSH 설정
# ============================================
RUN mkdir -p /run/sshd \
    && sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin no/' /etc/ssh/sshd_config \
    && sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config
# 브루트포스 대응 설정 (컨테이너 안에서 수동으로 넣었던 50-hardening.conf 를 이미지에 고정)
COPY sshd-hardening.conf /etc/ssh/sshd_config.d/50-hardening.conf
RUN echo "AllowUsers ${USERNAME}" >> /etc/ssh/sshd_config.d/50-hardening.conf

# tmux 공용 설정 (Dockerfile.dev 와 동일)
COPY tmux.conf /etc/tmux.conf

# ============================================
# 작업 디렉토리
# ============================================
WORKDIR /workspace
RUN chown -R ${USERNAME}:${USERNAME} /workspace

COPY entrypoint.sh /usr/local/bin/entrypoint.sh

EXPOSE 22 5001-5009

ENTRYPOINT ["entrypoint.sh"]
# -e: 컨테이너에 syslog 가 없으므로 sshd 로그를 표준 에러로 내보내 `docker logs cfd` 로 본다
CMD ["/usr/sbin/sshd", "-D", "-e"]
