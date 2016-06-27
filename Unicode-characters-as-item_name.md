PayPal default charset for your account is "windows-1252", which doesn't support unicode characters.

To fix this, you need to edit your PayPal settings:

Log on to your account. Assuming you have the new interface:
Choose Profile (top right) -> Profile and Settings -> My selling preferences -> PayPal button language encoding -> More options

Choose 'UTF-8' from the encoding menu and 'Yes' to the next question.

With this done, unicode characters do indeed come back correctly:

![screen correct chars](https://cloud.githubusercontent.com/assets/62745/8088365/a841a794-0f98-11e5-97a1-044a2053bf44.png)

Source: https://github.com/spookylukey/django-paypal/issues/87