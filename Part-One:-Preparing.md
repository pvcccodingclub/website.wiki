## Part One: Preparing

Our website lives entirely on GitHub. Any edit you make on here will immediately apply to the website.

To be able to edit the website without causing problems, we'll be creating a local version.

***

### 1. Setting up Git

To interact with the repository, first install **Git**:

#### Windows

Install [**Git for Windows**](https://git-scm.com/install/windows). Keep all installation options default.

#### macOS

Open **Terminal** and run:

```
xcode-select --install
```

#### Linux

Open **Terminal** and use your package manager. For example, on **Ubuntu**:

```
apt install git
```

***

### 2. Getting an SSH key

**Git** uses SSH keys to authenticate you. To generate your key, run:

```
ssh-keygen
```

Just ignore all the questions and keep pressing **Enter**.

Now on GitHub, go to [**Settings** > **SSH and GPG keys**](https://github.com/settings/keys).\
Click **New SSH key** and save the content of that **.pub** file.

Once completed, tell Ryan your GitHub username so he can add you.

***

### 3. Setting up Node.js

Open **Terminal** or **Command Prompt** and run:

#### Windows

```
powershell -c "irm https://community.chocolatey.org/install.ps1|iex"
choco install nodejs --version="24.11.1"
```

#### macOS and Linux

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
\. "$HOME/.nvm/nvm.sh"
nvm install 24
```

***

### 4. Setting up Visual Studio Code

Download the [Visual Studio Code](https://code.visualstudio.com/) editor.

We're going to install two extensions to make life a lot easier. Click **Extensions** in the left-hand toolbar and install the following:
* Astro
* MDX

***

### 5. Setting up the dev environment

Assuming Ryan has added you to the repository, we can finally create a local version!\
Click **Source Control** in the same left-hand toolbar and click **Clone Repository**. Enter the repository's URL:

```
git@github.com:pvcccodingclub/website.git
```

Once the project opens, in the top menu bar, click **Terminal** > **New Terminal** and run:

```
npm install
```

**You have officially set everything up!** You can now start making your first edits.