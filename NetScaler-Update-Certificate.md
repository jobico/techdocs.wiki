# Citrix NetScaler - Update certificate

> [!CAUTION] > **_!!!This solution is under construction!!!_**

## Introduction

This article will describe how to update an existing certificate binding to the Citrix ADC configuration.

Updating a certificate is a less work intensive option that adding a new certificate and change all the bindings. By updating the current certificate you will be able to update all the bindings at once. As soon as you hit the update button the new certificate will be active.

## Requirements

The following is required for this article:

- A pfx-certificate (with private key)
- The pfx password
- User with change permissions on the ADC

## Configuration

Configuration can be done via the GUI (web browser) or via CLI (PuTTY).

### [GUI](#tab/gui)

## GUI Configuration Steps

Make sure you are logged on to the Citrix ADC administration page.

When updating an existing certificate it's generally best to first unlink the current intermediate certificate.
Follow the following procedure to [Unlink a certificate](./adc-(un)link-a-certificate.md)

![add new certificate 001](./adc-update-existing-certificate/adc-update-existing-certificate-001.png)

1. Select _Traffic Management_
2. Select _SSL_
3. Select _Certificates_
4. Select _Server Certificates_
5. Now select the certificate you want to update. Right click (or click on the [...]) and select _Update_

![add new certificate 002](./adc-update-existing-certificate/adc-update-existing-certificate-002.png)

1. Check _Update the certificate and key_

![add new certificate 003](./adc-update-existing-certificate/adc-update-existing-certificate-003.png)

- Click _*Yes*_ to confirm that you want to update the Certificate

![add new certificate 004](./adc-update-existing-certificate/adc-update-existing-certificate-004.png)

1. Select the pfx-file (Local)
2. Select the pfx-file (Local)
3. Enter the password for the pfx-file
4. Click _OK_ to update the certificate

_**NOTE:** If the Key File Name field is not visible, un-check the option "Update the certificate an key" and check it again._

After clicking the install button the certificate will be uploaded to the ADC.

When the new certificate is added, link it to the intermediate certificate.
Follow the following procedure to [Link a certificate](./adc-(un)link-a-certificate.md)

### [CLI](#tab/cli)

## CLI Configuration Steps

Make sure you are connected via SSH to the ADC. E.g. by using PuTTY.

```text
#Show the config

show config
```

---

## Save

As always don't forget to [Save the Configuration](./adc-general-save-the-configuration.md)

## Change Log

### Version 0.1

#### Features

- Initial version

## More Information

[Citrix site](https://www.citrix.com)
