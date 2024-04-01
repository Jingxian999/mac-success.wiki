Welcome to the mac-success wiki!
steps to remove all the hard-coded environment secrects.
1. remove the browser: private_keys/AuthKey_3YK6J5LXFG.p8

2. Base64 Encode the File
On your local machine, you can base64 encode the file using the command line:

For macOS/Linux:

bash
Copy code
base64 /path/to/AuthKey_3YK6J5LXFG.p8
For Windows (in PowerShell):

powershell
Copy code
[Convert]::ToBase64String([IO.File]::ReadAllBytes("C:\path\to\AuthKey_3YK6J5LXFG.p8"))
This will output a string of base64-encoded text.

3. Copy the Base64-Encoded String
Copy the entire output string to your clipboard.

4. Add the Encoded String to GitHub Secrets
Now, go to your repository on GitHub and do the following:

Go to your repository where you want to add the secret.
Click on Settings.
On the left sidebar, click on Secrets.
Click on New repository secret.
Name your secret. It's common to use uppercase letters and underscores for secret names, e.g., AUTH_KEY_P8.
Paste the base64-encoded string into the Value field.
Click Add secret to save it.

5.Use the Secret in GitHub Actions
      - name: Decode API key
        run: |
          echo "${{ secrets.AUTH_KEY_P8 }}" | base64 --decode > AuthKey_3YK6J5LXFG.p8

      - name: Set API key path
        run: |
          echo "API_KEY_PATH=$PWD/AuthKey_3YK6J5LXFG.p8" >> $GITHUB_ENV


6. modify the original  API_KEY_PATH: ./private_keys/AuthKey_3YK6J5LXFG.p8 to --key "$API_KEY_PATH"


