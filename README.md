# docker-kubernetes_docker-day-piracicaba-2026-09
Conteúdos da apresentação "Docker e Kubernetes: dicas e truques para descomplicar sua vida ao trabalhar com containers!". Tecnologias abordadas: Kubernetes, Docker, Linux, Azure Kubernetes Service, Grafana, Prometheus, OpenTelemetry, Azure DevOps, KEDA, Visual Studio Code...

## Algumas dicas e truques

### Container Tools for Visual Studio Code

Uma alternativa a ferramentas licenciadas.

Link: **https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-containers**

Testes:

```bash
docker run -e "EndpointRequest=https://httpbin.org/get" -d renatogroffe/dotnet10-worker-httprequest:2
```

### Kor - objetos em desuso num cluster Kubernetes

Link: **https://github.com/yonahd/kor**

Pipeline de exemplo: **https://github.com/renatogroffe/azuredevops-kubernetes-kor**

### k9s - Monitoramento e gerenciamento de objetos do Kubernetes via interface + linha de comando

Link: **https://k9scli.io/**

### Escalabilidade com KEDA

Link: https://keda.sh/

Exemplo de uso do Cron Scaler: https://github.com/renatogroffe/kubernetes-keda-cron_worker-fake-dotnet

### Scanning de vulnerabilidades com Trivy

Link: **https://trivy.dev/**

Exemplo: **https://github.com/renatogroffe/trivy_operator-aks-managed_prometheus** 

### Guias de Segurança

- OWASP Kubernetes Top Ten: **https://kubernetes-top10.owasp.org/**
- Docker Security Cheat Sheet - OWASP: **https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html**
- Kubernetes Security Cheat Sheet - OWASP: **https://cheatsheetseries.owasp.org/cheatsheets/Kubernetes_Security_Cheat_Sheet.html**

### Certificações gratuitas

* Linux Foundation: **https://training.linuxfoundation.org/full-catalog/?_sfm_price=0**

* Grafana: **https://learn.grafana.com/**

---

## Informações sobre o evento

Título da apresentação: **Docker e Kubernetes: dicas e truques para descomplicar sua vida ao trabalhar com containers!**

Evento: **DOCKER Day Região Metropolitana de Piracicaba**

Data: **12/09/2026 (sábado)**

Tecnologias e tópicos abordados: **Kubernetes, Docker, Containers, Linux, Azure Kubernetes Service, Grafana, Prometheus, OpenTelemetry, Azure DevOps, KEDA, Visual Studio Code, Microsoft Azure, Azure Managed Grafana, Azure Managed Prometheus, Cybersegurança, Trivy, Ataques de Supply Chain, Segurança, k9s, Kor, OWASP...**

Número de participantes: **48 pessoas**

Link do evento (inscrições): [**Eventiza**](https://eventiza.com.br/evento/docker-day-regiao-metropolitana-de-piracicaba)

Divulgação do evento: [**Instagram**](https://www.instagram.com/p/Dc_65ZWBVyP/) | [**LinkedIn**](https://www.linkedin.com/posts/dockerday-docker-kubernetes-share-7502449499617792000-JmGS/)

Local: **Parque Tecnológico Piracicaba “Engenheiro Agrônomo Emílio Bruno Germek” - Rua Cezira Giovanoni Moretti, 600 - Jardim Santa Rosa - Piracicaba-SP - CEP: 13414-157**

Acesse este [**link**](/img/) para visualizar todas as fotos da apresentação.

Esta palestra foi realizada em conjunto com meu amigo **Milton Camara (Microsoft MVP)**.

Deixo aqui meus agradecimentos ao **Levi Leopoldino Alves (DOUGBR)**, ao **Alexandre Ballestero (DEVPIRA)**, ao **Fábio Baldin (DEVPIRA)** e demais organizadores  por todo o apoio para que participássemos como palestrantes neste evento.

---

![Renato e Milton palestrando 1](img/renato-milton-08.jpg)

![Renato e Milton palestrando 2](img/renato-milton-10.jpg)

![Renato e Milton palestrando 3](img/renato-milton-09.jpg)

![Renato e Milton palestrando 4](img/renato-milton-01.jpg)

![Público 1](img/renato-milton-15.jpg)

![Banner](img/banner-dockerday-piracicaba-renatogroffe.jpg)

![Divulgação LinkedIn](img/linkedin-01.png)
