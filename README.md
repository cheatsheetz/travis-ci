# Travis CI Cheat Sheet

## Basic .travis.yml
```yaml
language: node_js
node_js:
  - "16"
  - "18"
  - "20"

os:
  - linux
  - osx

cache:
  directories:
    - node_modules

before_script:
  - npm install -g eslint

script:
  - npm test
  - eslint .

after_success:
  - npm run coverage

jobs:
  include:
    - stage: test
      script: npm test
    - stage: deploy
      script: skip
      deploy:
        provider: heroku
        api_key: $HEROKU_API_KEY
        app: my-app-staging
        on:
          branch: develop
    - stage: deploy
      script: skip
      deploy:
        provider: s3
        access_key_id: $AWS_ACCESS_KEY_ID
        secret_access_key: $AWS_SECRET_ACCESS_KEY
        bucket: my-s3-bucket
        skip_cleanup: true
        on:
          branch: main

env:
  global:
    - NODE_ENV=test
  matrix:
    - TEST_SUITE=unit
    - TEST_SUITE=integration

services:
  - docker
  - postgresql
  - redis-server

addons:
  postgresql: "13"
  apt:
    packages:
      - postgresql-13
      - postgresql-client-13

notifications:
  email:
    - admin@example.com
  slack: team:token#channel
```

## Advanced Configuration
```yaml
# Build matrix
matrix:
  include:
    - os: linux
      dist: ubuntu
      sudo: required
    - os: osx
      osx_image: xcode12
  allow_failures:
    - os: osx
  fast_finish: true

# Conditional builds
if: branch = main OR type = pull_request

# Custom deployment
deploy:
  - provider: script
    script: ./deploy.sh staging
    on:
      branch: develop
  - provider: script
    script: ./deploy.sh production
    on:
      branch: main
      condition: $TRAVIS_TAG =~ ^v[0-9]+\.[0-9]+\.[0-9]+$
```

## Official Links
- [Travis CI Documentation](https://docs.travis-ci.com/)
- [Build Configuration](https://docs.travis-ci.com/user/build-config/)
- [Deployment](https://docs.travis-ci.com/user/deployment/)