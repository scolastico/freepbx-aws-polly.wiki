*"Beginner friendly"*

## Creating an AWS Account, IAM User with access to Polly, and Generating Access Keys

This guide will walk you through the process of creating an AWS account, creating an IAM user with access to Polly, and generating access keys for that user.

### Step 1: Create an AWS Account

To create an AWS account, follow these steps:

1.  Go to the AWS homepage at [aws.amazon.com](https://aws.amazon.com/).
2.  Click the "Create an AWS Account" button.
3.  Follow the prompts to create your account.

### Step 2: Create an IAM User with Access to Polly

To create an IAM user with access to Polly, follow these steps:

1.  Go to the AWS Management Console and sign in to your account.
2.  Click on the "IAM" service.
3.  Click on "Users" in the left-hand menu.
4.  Click the "Add user" button.
5.  Enter a name for the user and check the box next to "Programmatic access".
6.  Click "Next: Permissions".
7.  Select "Attach existing policies directly" and search for "AmazonPollyReadOnlyAccess" and "AmazonPollyFullAccess" policies.
8.  Check the boxes next to the policies you want to attach.
9.  Click "Next: Tags" and add any tags you want to apply.
10. Click "Next: Review" and review the details of the user.
11. Click "Create user" to create the user.

### Step 3: Generate Access Keys

To generate access keys for the IAM user you just created, follow these steps:

1.  In the IAM console, click on the user you just created.
2.  Click on the "Security credentials" tab.
3.  Under "Access keys", click the "Create access key" button.
4.  Your access key ID and secret access key will be displayed. Make sure to download the secret access key, as it will not be shown again.
5.  Use these keys in your code or application to access Polly.

## Installing freepbx-aws-polly and Setting up FreePBX with Polly Text-to-Speech Engine

This guide will walk you through the process of installing freepbx-aws-polly and setting up FreePBX with the Polly text-to-speech engine.

### Step 1: Install freepbx-aws-polly

To install freepbx-aws-polly, follow these steps:

1.  Open your terminal and run the following command:
    ```bash
    curl -s https://raw.githubusercontent.com/scolastico/freepbx-aws-polly/main/install.sh | bash
    ```
    
2.  Follow the instructions on the screen. If this is your first time running it, you will be asked for the IAM access key and some information about the languages.
    
3.  If you want to change the configuration later, you can run the following command:
    ```bash
    /opt/scolastico/freepbx-aws-polly/bin --install
    ```
    or edit the configuration file directly in `/opt/scolastico/freepbx-aws-polly/config.json`.

4.  If you want to test it, run the following command:
    ```bash
    /opt/scolastico/freepbx-aws-polly/bin --text 'Hello World! I am a speech output!' --mp3 './hello-world.mp3' --wav './hello-world.wav'
    ```
    This command will create two files named `hello-world.mp3` and `hello-world.wav` in the current directory.
    
### Step 2: Set up FreePBX

To set up FreePBX with the Polly text-to-speech engine, follow these steps:

1.  Login to your FreePBX web interface.
2.  Go to "Settings" and click on "Text to Speech Engines".
3.  Click on the "Add TTS Engine" button.
4.  Enter the following information:
    *   Engine name: polly
    *   Engine path: `/opt/scolastico/freepbx-aws-polly/bin`
5.  Click on the "Submit" button to save the configuration.

That's it! You have now installed freepbx-aws-polly and set up FreePBX with the Polly text-to-speech engine. You can now use Polly to generate speech output in your FreePBX system.


## Troubleshooting
If something does not seem to work, check the log files:

```bash
tail -f /opt/scolastico/freepbx-aws-polly/logs/combined.log
```

If this does not help, you are always welcome to open an
[issue](https://github.com/scolastico/freepbx-aws-polly/issues).