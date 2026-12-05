## День 1: плохой пайплайн (Bad Practices)

После того, как мы ввели секреты в GithubActions, был написан bad practices.yml.

![Плохой пайплайн](Screens/Actions.png)

```yml
name: Bad Pipeline 
on: [push]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2 

      - name: Build Docker image
        run: |
          docker build -t ${{ secrets.DOCKER_USER }}/notes-backend:latest -f backend/dockerfile.good_backend ./backend
          
      - name: Login to Docker Hub
        run: |
          echo "${{ secrets.DOCKER_PASS }}" | docker login -u "${{ secrets.DOCKER_USER }}" --password-stdin          
          
      - name: Push image
        run: docker push ${{ secrets.DOCKER_USER }}/notes-backend:latest
        
      - name: Deploy
        env:
          DOCKER_USER: ${{ secrets.DOCKER_USER }}
        run: |
          docker compose up -d

```
Что здесь плохого?
1) Мы наняли стажера из 2019 года (потрясная строчка actions/checkout@v2)
actions/checkout по идее скачивает код из репо на виртуальную машину, где выполняется пайплайн. @v2 вышла в 2019 году. Это свежая-готовая дверь для злоумышленника, т.к. можно теоретически сделать нехороший коммит, поставить тег @v2 на него и запустить код. Ну и плюсом все эти приколы-уязвимости, которые устранили в новых версиях все еще портят жизнь в старой.

2) Мы сожгли мосты (/notes-backend:latest)
Ура ура, с этим чудом каждая ошибка будет финальной, ибо с ней откатиться не получится. Пусть мы изменили код и все, как обычно, сломали. И запушили. Старый образ с тегом :latest этим перезаписывается. Вернуться назад невозможно, потому что теперь у нас ТОЛЬКО ОДИН образ :latest. Прощайте, принципы гитхаба, нам на вас плевать.

3) Мы точно решили, что все будет хорошо (docker compose up -d)
Контейнер запускается в фоновом режиме, и все глубоко фиолетово, что там дальше с ним произойдет. Пусть вылезет хоть 200 ошибок, мы все равно покрасим флажок на Гите в зеленый, т.к. мы верим в добро и чудо. И в то, чтобы бедный разраб в пятницу вечером не страдал дополнительно. Пайплайн завершиться не проверив, были ли ошибки в деплое.

4) Мы не хотим заморачиваться тестами. (docker build -t)
Отличная идея. Теперь если мы забудет точку с запятой в конце строчки то 1)Плохой пайплайн сразу начинает собирать Docker-образ. И не важно, есть там ошибки или нет. 2) Docker успешно собирается! Пайплайн зеленый! Все счастливы! 3)Сервер запускает контейнер. Приложение пытается стартовать, натыкается на ошибку в коде и падает. Сайт лежит.

5) Мы не проверяем срок годности на йогурте (Trivy нет)
Т.к. нет сканера уязвимостей Trivy, то спокойно ставится какой-нибудь устаревший питон или какая-нибудь левая библиотека, сделаная на коленке в гараже 13-летним пацаном из Антарктиды. Дальше тот же пацан сканирует наши порты,эксплуатирует дырку в библиотеке, захватывает контейнер - и вуаля, теперь уже мы не пишем заметки, а майним крипту (гораздо более прибыльное дело). Или боремся за независимость Антарктиды от пингвинов. 

6) Мы слишком сильно любим лего. (Нет Кэша)
Да зачем нужен этот кэш pip, если можно каждый раз весело заниматься DIY? 
GitHub Actions создает чистую виртуальную машину при первом запуске пайплайна. Пайплайн выполняет pip install -r requirements.txt. Он качает 200 МБ из интернета. Это занимает 2 минуты. Нам позарез понадобилось добавить еще 1 комментарий, пайплайн пересобирается, и вот, GitHub Actions снова создает чистую машину. И снова качает те же 200 МБ. Опять 2 минуты.

```bash
git add .
git commit -m "bad pipeline"
git push
```

![Плохой пайплайн успешно пропускает код](Screens/badPipeActions.png)

## День 2: жирный образ
Теперь создадим "жирный" образ для бэкэнда и запустим на нем Trivy.
Для жирного образа понизим версию питона и уберем - slim - alpine. Дополнительно добавим несколько уязвимых пакетов.

```dockerfile
FROM python:3.11
WORKDIR /app

RUN apt-get update && apt-get install -y \
    curl \
    wget \
    git \
    vim \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
EXPOSE 5100
CMD ["gunicorn", "--bind", "0.0.0.0:5100", "--worker-tmp-dir", "/tmp", "run:app"]

```

```powershell
docker build -t notes-backend:fat -f backend/dockerfile.fat_backend ./ backend                                 
docker images | findstr fat     
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image --timeout 30m --severity CRITICAL,HIGH notes-backend:fat > trivy_before.txt  


```
![Fatness](Screens/fatnessDoc.png)
![Trivy](Screens/FatTrivy.png)
Потрясающе. Напишем отдельный воркфлоу для жирного образа. 

```yaml
name: Trivy Security Gate (fat image)
on: [push]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4 # тут хорошая практика: берем v4

      - name: Build fat image
        run: docker build -t notes-backend:fat -f backend/dockerfile.fat_backend ./backend

      - name: Run Trivy (fail on CRITICAL)
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          image-ref: notes-backend:fat
          severity: CRITICAL,HIGH
          exit-code: '1'
          format: table
```
Важная вещь - exit-code: '1' = если Trivy находит хотя бы одну уязвимость уровня CRITICAL (или HIGH, т.к. мы указали оба), шаг завершается с кодом 1, джоба краснеет, и деплой не происходит.


![Trivy](Screens/FailGit1Triv.png)
![Trivy](Screens/FailGit2Triv.png)

В итоге видно, что Trivy не пропускает жирный образ.

## День 3: хороший пайплайн

Теперь исправим исходный пайплайн.

```yml
name: Good Pipeline
on: [push]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4.2.2

      - name: Set up Python
        uses: actions/setup-python@v5.6.0
        with:
          python-version: '3.13'
          cache: pip
          cache-dependency-path: backend/requirements.txt

      - name: Install dependencies
        working-directory: backend
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest ruff

      - name: Lint
        working-directory: backend
        run: ruff check .

      - name: Build Docker image
        run: |
          docker build \
            -t ${{ secrets.DOCKER_USER }}/notes-backend:${{ github.sha }} \
            -t ${{ secrets.DOCKER_USER }}/notes-backend:latest \
            -f backend/dockerfile.good_backend ./backend

      - name: Trivy Security Scan
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          image-ref: ${{ secrets.DOCKER_USER }}/notes-backend:${{ github.sha }}
          format: table
          exit-code: '1'
          ignore-unfixed: false
          vuln-type: os,library
          severity: CRITICAL
          trivy-version: 'v0.58.2'

      - name: Login to Docker Hub
        uses: docker/login-action@v3.4.0
        with:
          username: ${{ secrets.DOCKER_USER }}
          password: ${{ secrets.DOCKER_PASS }}

      - name: Push image
        run: |
          docker push ${{ secrets.DOCKER_USER }}/notes-backend:${{ github.sha }}
          docker push ${{ secrets.DOCKER_USER }}/notes-backend:latest

      - name: Deploy
        env:
          DOCKER_USER: ${{ secrets.DOCKER_USER }}
          IMAGE_TAG: latest
        run: |
          docker compose pull backend
          docker compose up -d --build --remove-orphans

      - name: Health Check
        run: |
          for i in {1..15}; do
            if curl -fsS http://localhost:5100/health; then
              echo "Service is healthy!"
              exit 0
            fi
            sleep 2
          done

          echo "Service failed to start!"
          docker compose logs backend
          exit 1
```
Чем же хороша эта версия? Во-первых, мы обновили ```actions/checkout@v2``` до v4.2.2. Актуальная версия намного безопаснее.

Во-вторых, добавили кеширование ```pip```, поэтому теперь при повторном запуске пайплайна одни и те же зависимости не будут загружаться еще раз.

Перед сборкой теперь есть ```Lint```, который анализирует python-файлы и обнаруживает различные проблемы (вроде неиспользуемых импортов). 

Что же такое ```Trivy Security Scan```? Этот блок отвечает за поиск уязвимостей в программном обеспечении. Например, если в образе используется старая версия библиотеки, для которой уже опубликована критическая уязвимость CVE, Trivy может её обнаружить. Так что Антарктида, к сожалению (или к счастью?), останется под контролем пингвинов.

Также добавили уникальный тег вместо ```latest```. Теперь, если новая версия окажется неисправной, можно будет вернуться к предыдущему образу по его SHA-тегу.

Кроме того, в новой версии пайплайна появился ```Health Check```, выполняющий до 15 попыток проверки сервера. Если все попытки неудачны, пайплайн завершается ошибкой.

![Good Pipeline](Screens/good-pipeline-ok.png)

## День 4: чиним "жирный" образ

Итак, возьмем легкий базовый образ и обновим пакеты.

```dockerfile
...
FROM python:3.14-slim-trixie AS runtime

RUN apt-get update \
    && apt-get upgrade -y \
    && rm -rf /var/lib/apt/lists/*
...
```
![Good Backend](Screens/good-backend.png)
![Trivy](Screens/SlimTrivy.png)

Теперь все CRITICAL ушли. Ура!

Напишем воркфлоу для легкого образа:

```yml
name: Trivy Security Gate (slim image)
on: [push]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Build slim image
        run: docker build -t notes-backend:good -f backend/dockerfile.good_backend ./backend

      - name: Run Trivy (fail on CRITICAL)
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          image-ref: notes-backend:good
          severity: CRITICAL
          exit-code: '1'
          format: table
```

![Slim Backend](Screens/slim-backend.png)

То есть Trivy пропустил образ.

![Servis zhiv](Screens/servis-zhivoy.png)

Наконец, показываем, что сервис жив.

## Звездочка

Итак, хранение версий по тегам у нас уже настроено (см. день 3). Теперь будем ломать прод. Для этого изменим файл app/\__init\__\.py.

Было:
```python
@app.get("/health")
def health():
    return {
        "status": "ok",
    }
```

Стало:
```python
@app.get("/health")
def health():
    return {
        "status": "broken",
    }, 500
```

Закоммитим эту прелесть и посмотрим, что выйдет.
image: ${DOCKER_USER:-local}/notes-backend:${IMAGE_TAG:-latest}
![Servis zhiv](Screens/BreakProd1.png)
Как видно, упали 3 проверки из 4. Не упал только воркфлоу триви, который, собственно, и не проверяет, здоров ли наш образ, а только смотрит на предмет страшных вирусов, уязвимостей и прочего. Вот так выглядит упавший good workflow. 
![Servis zhiv](Screens/BreakProd2.png)

В хорошем пайплайне (см. День 3) при каждой сборке мы вешаем на образ два тега: latest и ${{ github.sha }} (уникальный хеш коммита). Все предыдущие версии сохраняются в Docker Hub. Это значит, что в любой момент времени у нас есть доступ к любому предыдущему рабочему образу, а не только к последнему latest. Это и позволяет откатываться на прошлую версию.

![badDocker](Screens/starBreak.png)

```bash
  # рабочий образ (код со status: ok, нормальный ямл)
  docker build -t local/notes-backend:good -f backend/dockerfile.good_backend ./backend
  curl.exe -i http://localhost:5100/health
  # не рабочий образ (испорченный ямл)
  docker build -t local/notes-backend:bad -f backend/dockerfile.good_backend ./backend
  $start = Get-Date
  $env:IMAGE_TAG="good"
  docker compose up -d
  $end = Get-Date
  $total = ($end - $start).TotalSeconds
  Write-Host "Время отката: $total секунд"
  curl.exe -i http://localhost:5100/health
```

Здесь сначала собирается образ с тегом local/notes-backend:good - это версия с нормальным кодом в run app. И дальше проверяем, живой ли образ через healthcheck. Затем собирается плохой образ с испорченным healthcheck - здесь используются локальные теги good и bad для отката. Далее начинаем замер времени и откатываемся на good.

![badDocker](Screens/starTiming.png)

![badDocker](Screens/healthyStar.png)

Но однако лучше, когда можно откатываться по коммитам. Напишем специальный воркфлоу для отката (отдельный yaml).

```yaml
name: Rollback

on:
  workflow_dispatch:
    inputs:
      sha:
        description: "SHA образа для отката"
        required: true
        type: string

jobs:
  rollback:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4.2.2

      - name: Login to Docker Hub
        uses: docker/login-action@v3.4.0
        with:
          username: ${{ secrets.DOCKER_USER }}
          password: ${{ secrets.DOCKER_PASS }}

      - name: Rollback backend to SHA
        env:
          DOCKER_USER: ${{ secrets.DOCKER_USER }}
          IMAGE_TAG: ${{ inputs.sha }}
        run: |
          set -euo pipefail
          echo "Откат backend на тег $IMAGE_TAG"

          START=$(date +%s)

          docker compose pull backend
          docker compose up -d --remove-orphans backend

          ok=0
          for i in $(seq 1 15); do
            if curl -fsS http://localhost:5100/health; then
              ok=1
              break
            fi
            sleep 2
          done

          END=$(date +%s)
          SEC=$((END - START))

          if [ "$ok" -eq 1 ]; then
            echo "Время отката: ${SEC} сек"
            echo "Откат выполнен" >> "$GITHUB_STEP_SUMMARY"
            echo "- Тег: \`$IMAGE_TAG\`" >> "$GITHUB_STEP_SUMMARY"
            echo "Время отката: **${SEC} сек**" >> "$GITHUB_STEP_SUMMARY"
            curl -i http://localhost:5100/health
          else
            echo "сервис не поднялся"
            docker compose logs backend
            exit 1
          fi

```
Общая идея такая - нажимаем Run workflow, вписываем SHA предыдущей рабочей версии - и джоба: логинится в Docker Hub, тянет образ с этим тегом, пересоздаёт на нём backend через compose, ждёт, пока /health реально ответит 200, и замеряет время от pull до первого успешного ответа. Если сервис не поднялся за 30 секунд — джоба краснеет и показывает логи, чтобы не было молча зелёного отката. 

Эта штука запускается только вручную из вкладки Actions, а не по пушу (вторая строчка). При начале джобы нужно передать inputs.sha  - хеш нужного коммита, куда хочется откатиться.Rollback backend to SHA — основной шаг отката: set -euo pipefail заставляет упасть при любой ошибке. env пробрасывает DOCKER_USER из секретов и IMAGE_TAG из входного sha в шаг. Дальше в цикле делаются запросы, пока не получается ответ 200 ОК. 


![badDocker](Screens/rollbackHash.png)
![badDocker](Screens/rollbackFull.png)

Видно, что в этом случае время отката быстрее, чем локальное время отката.
