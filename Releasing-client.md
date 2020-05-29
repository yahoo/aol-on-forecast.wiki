## Background
Follow all the steps below to release with your newly generated key. Otherwise start from Step 2.

## Step 0. Generate and push keys
**Note:** The same key will be used for publishing. Engineers would typically want to start with Step 1.

```brew install gpg
gpg --gen-key # should now find files in ~/.gpg 
gpg --list-keys
  /Users/talemu15/.gnupg/pubring.kbx
  ----------------------------------
  pub   rsa2048 2020-05-28 [SC] [expires: 2022-05-28]
        C610DF214B9244F159AC13CBF0C4CB9AB27B5DFD
  uid           [ultimate] Tilaye Alemu <tilaye.alemu@verizonmedia.com>
  sub   rsa2048 2020-05-28 [E] [expires: 2022-05-28]
gpg --keyserver hkp://pool.sks-keyservers.net --send-keys C610DF214B9244F159AC13CBF0C4CB9AB27B5DFD
gpg --keyserver hkp://keyserver.ubuntu.com --send-keys C610DF214B9244F159AC13CBF0C4CB9AB27B5DFD
```

## Step 1. Prepare sbt
You need pubring.kbx and secret from the previous step, as well as Sonatype credentials. Reach out to @tilayealemu if you don't have those.

```mkdir ~/.sbt/gpg
gpg -a --export-secret-keys > ~/.sbt/gpg/secring.asc
echo "realm=Sonatype Nexus Repository Manager
host=oss.sonatype.org
user=<redacted>
password=<redacted>" > ~/.sbt/sonatype_credentials
```

## Step 2. Publish
- First: `cd client && sbt publishSigned`
- Login to Sonatype and go to: https://oss.sonatype.org/#stagingRepositories
- Select the newly released jar and close it. Then look in Activity tab. It should pass all checks.
- Select and Release
- You should then find your jar in Maven Central: https://repo1.maven.org/maven2/com/aol/one/reporting/forecast-api-client_2.11/