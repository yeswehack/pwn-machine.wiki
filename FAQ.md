## Frequently Asked Questions (FAQ)

**> How I can reset my password/2FA?**
You can run `docker exec -it pm_manager bash python reset_auth.py` and restart the manager docker.

**> Why I can't open web shell?**

Web shell uses websockets which are only available in HTTPS. We invite you to configure an SSL certificate on PwnMachine and try again.