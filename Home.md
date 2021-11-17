# Art Class App Developer Guide

## Table of Contents

- [Art Class App Developer Guide](#art-class-app-developer-guide)
  - [Table of Contents](#table-of-contents)
  - [Prerequisites](#prerequisites)
    - [`Node.js`](#nodejs)
    - [`ionic` framework](#ionic-framework)
    - [Amazon Amplify](#amazon-amplify)
    - [Android Studio (Android SDK)](#android-studio-android-sdk)
  - [Build and run the project](#build-and-run-the-project)
    - [Run in browser](#run-in-browser)
    - [Run in Android Studio](#run-in-android-studio)

## Prerequisites

This project requires the following components to run properly: `Node.js`, `ionic` framework and AWS Amplify CLI. If you would like to run on Android devices, you would also need to install Android Studio.

### `Node.js`

Install `Node.js` LTS (Currently `14.18.0`). You can directly download `Node.js` from [the official website](https://nodejs.org/en/). However, it is recommended to use [`nvs`](https://github.com/jasongin/nvs) to manage the `Node.js` distribution on your machine.

To install `nvs`, simply run the following commands according to the OS of your local machine:

```shell
# Windows
choco install nvs
# Mac, Linux
export NVS_HOME="$HOME/.nvs"
git clone https://github.com/jasongin/nvs "$NVS_HOME"
. "$NVS_HOME/nvs.sh" install
```

After installation, restart a new terminal to verify installation by typing

```shell
nvs --version
```

And then add `Node.js` LTS to `nvs` and activate it

```shell
# Add Node.js LTS to nvs
nvs add lts
# Activate LTS
nvs use lts
```

Optionally, you can add `Node.js` LTS to your `PATH` to avoid repetitively activate it

```shell
nvs link lts
```

Verify the activation of the correction `Node.js` by the following command

```shell
node --verison
```

which should print `v14.18.0`.

### `ionic` framework

Install `ionic` framework *globally* through `npm` (`yarn` or `pnpm` not recommended)

```shell
npm install -g @ionic/cli
```

Verify the installation by the following command

```shell
ionic --version
```

### Amazon Amplify

Install `amplify cli` *globally* through `npm` (`yarn` or `pnpm` not recommended).

```shell
npm install -g @aws-amplify/cli
```

Follow the instructions in [Amplify CLI documentation](https://docs.amplify.aws/cli/start/install/) if it is your first time installing

### Android Studio (Android SDK)

Install [Android Studio](https://developer.android.com/studio). It has already included the Android SDK.

Our application targets **API 29** or above.

## Build and run the project

Clone the repo and navigate to the *root* direcotry of this repo.

```shell
git clone https://github.com/cloudtrack/snu_class_2021_art.git
cd snu_class_2021_art
```

Run `npm install` to install other not globally required dependencies.

```shell
npm install
```

Set up local amplify backend environment.

```shell
amplify pull
```

Since this is an Android application, add `android` as a target platform to `ionic capacitor`

```shell
ionic cap add android
```

Simply run the following command to build to Android platform.

```shell
ionic cap build android
```

### Run in browser

```shell
ionic serve
```

### Run in Android Studio

Open the directory `android` in Android Studio and click `run` to see the application running on an emulator
