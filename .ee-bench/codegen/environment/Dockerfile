FROM debian:12.11

RUN apt-get update && apt-get install --no-install-recommends -y \
  ca-certificates \
  gpg \
  wget \
  && rm -rf /var/lib/apt/lists/*

RUN \
  wget -O- https://apt.corretto.aws/corretto.key | gpg --dearmor -o /etc/apt/trusted.gpg.d/corretto-keyring.gpg && \
  echo "deb [signed-by=/etc/apt/trusted.gpg.d/corretto-keyring.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list

RUN apt-get update && apt-get install --no-install-recommends -y \
  curl \
  gcc \
  git \
  java-21-amazon-corretto-jdk \
  jq \
  less \
  libfontconfig1 \
  libfreetype6-dev \
  net-tools \
  openssh-client \
  procps \
  unzip \
  && rm -rf /var/lib/apt/lists/*

RUN ln -s /usr/lib/jvm/java-21-amazon-corretto /usr/lib/jvm/intellij

RUN apt-get update && apt-get install --no-install-recommends -y \
  java-1.8.0-amazon-corretto-jdk \
  maven \
  && rm -rf /var/lib/apt/lists/*

ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto

RUN \
  mkdir /evaluation-project && \
  cd /evaluation-project && \
  git init && \
  git remote add origin https://github.com/dpaia/jib && \
  git fetch origin --depth 1 440bd4897c6c427cc9a491128aa76c72378d605b && \
  git reset --hard FETCH_HEAD

WORKDIR /evaluation-project

ENV GRADLE_OPTS='-Dorg.gradle.jvmargs=-XX:MaxMetaspaceSize=1g'

ENV GRADLE_USER_HOME=/usr/local/.gradle

RUN ./gradlew --no-daemon clean assemble

RUN \
  git config user.email "build@local" && \
  git config user.name "Build" && \
  git add -A && \
  git diff --cached --quiet || git commit --no-verify -m "Auto-commit changes"

ENV EVALUATION_PROJECT_SDK_DROP=true

ENV EVALUATION_IS_CLI_TESTRUNNER=true

ENV EVALUATION_INSTANCE_ID=googlecontainertools__jib-4144

RUN groupadd -g 1000 nonroot && \
  useradd -u 1000 -m nonroot -g 1000 && \
  chown -R nonroot:nonroot /home/nonroot/ || true && \
  chown -R nonroot:nonroot /usr/local/.gradle/ || true && \
  chown -R nonroot:nonroot /evaluation-project/

USER 1000

RUN \
  export SHELL=/bin/bash && \
  curl -o- https://fnm.vercel.app/install | bash - && \
  /home/nonroot/.local/share/fnm/fnm install 24 && \
  /home/nonroot/.local/share/fnm/fnm alias 24 code-agents

ENV PATH=/home/nonroot/.local/share/fnm/aliases/code-agents/bin:$PATH

RUN printf 'export PATH=/home/nonroot/.local/share/fnm/aliases/code-agents/bin:$PATH\n' >> ~/.profile

LABEL ee-bench.type="codegen"
LABEL ee-bench.version="1.0"
RUN rm -rf /evaluation-project/.ee-bench/ 2>/dev/null || true
