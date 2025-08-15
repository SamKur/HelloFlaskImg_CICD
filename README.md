## This project shows how to work with github actions

Make sure you set the following secrets in your GitHub repository:
```https://github.com/<githubusername>/<reponame>/settings/secrets/actions```

DOCKER_USERNAME and
DOCKER_PASSWORD

After CICD's work test by running this image from your account to local docker

```docker run -p 5000:5000 <your-dockerhub-username>/flasktest-app:latest```