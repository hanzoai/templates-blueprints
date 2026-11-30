## First sign-in

1. Deploy the stack. In the platform, enable HTTPS for the `sitewatcher`
   service on port `8080`. If you change the domain, set
   `SITEWATCHER_HOST` to the new hostname and redeploy.
2. Open a terminal for the `sitewatcher` container and run:

   ```sh
   sitewatcher setup
   ```

3. Choose a username and password at the prompts, then sign in at
   `https://<your-domain>/login/`.

Run setup once. The web service and worker share the same data volume.
