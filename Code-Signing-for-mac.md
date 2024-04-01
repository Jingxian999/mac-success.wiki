If you are building for macOS, you'll want your code to be [signed](https://samuelmeuli.com/blog/2019-04-07-packaging-and-publishing-an-electron-app/#code-signing). GitHub Actions therefore needs access to your code signing certificates:

Open the Keychain Access app or the Apple Developer Portal. Export all certificates related to your app into a single file (e.g. certs.p12) and set a strong password
Base64-encode your certificates using the following command: base64 -i certs.p12 -o encoded.txt
In your project's GitHub repository, go to Settings → Secrets and add the following two variables:
mac_certs: Your encoded certificates, i.e. the content of the encoded.txt file you created before
mac_certs_password: The password you set when exporting the certificates

Add the following options to your workflow
- name: Decode and Import the Code Signing Certificate
        if: matrix.os == 'macos-latest'
        run: |
            echo "${{ secrets.mac_certs }}" | base64 --decode > mac_certificate.p12
            # Create a temporary keychain
            security create-keychain -p "temporary-password" temp.keychain
            # Import the certificate to the temporary keychain
            security import mac_certificate.p12 -k ~/Library/Keychains/temp.keychain -P ${{ secrets.mac_certs_password }} -T /usr/bin/codesign
            # Make sure codesign is allowed to access the keychain
            security set-key-partition-list -S apple-tool:,apple: -s -k "temporary-password" ~/Library/Keychains/temp.keychain
            # Add the temporary keychain to the list of searchable keychains
            security list-keychains -s ~/Library/Keychains/temp.keychain
            # Unlock the keychain
            security unlock-keychain -p "temporary-password" ~/Library/Keychains/temp.keychain
        env:
            mac_certs_password: ${{ secrets.mac_certs_password }}
