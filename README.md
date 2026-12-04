# Kanvaz beta testing

This repository is private. It is where Kanvaz test builds and your feedback live,
and nobody outside the testers can see it. Thank you for helping.

## The weekly rhythm

Kanvaz ships at the weekend, so testing runs on a fixed week.

| When | What happens |
|---|---|
| Friday | A new test build appears under [Releases](../../releases) as a pre-release, with notes on what changed and what to try |
| Friday to Monday | Install it when it suits you and work through the checklist below |
| By Monday | Send your result using the "Weekly test report" issue form, even if everything was fine |
| Monday | Blockers are fixed or the release waits. The release goes out once the build is good |

If you cannot test one week, skip it. Nobody will chase you.

## How to test a build

1. Download the installer for your system from the newest pre-release. Windows has a
   setup `.exe`, Linux has an `.AppImage`. Check the download against `SHA256SUMS.txt`
   if you like.
2. Use a scratch profile if you want to keep your real boards safe. The notes on each
   build say how.
3. Use Kanvaz the way you normally do for a few days. Real work finds more than a
   checklist does.
4. Go through the [weekly checklist](WEEKLY_CHECKLIST.md) once.
5. File a **Weekly test report** by Monday. File a separate **Bug report** for each
   problem so it can be tracked on its own.

Test builds are not signed, so Windows may warn that the publisher is unknown. Choose
More info, then Run anyway. Test builds can also have bugs that the release will not,
so keep your boards backed up.

## What to include in a bug report

What you did, what you expected, what happened, and your system. A screenshot or a
short screen recording helps a lot. If Kanvaz shows an error with a code, copy it.

## Privacy

Your reports stay in this repo. Test builds make no network calls except the ones the
normal app makes, and nothing is sent anywhere automatically. Please do not attach
boards that hold other people's private images.

## Contact

Open an issue here, or write to atharva.patil.cg@gmail.com. There is no Discord
requirement and no group chat. Everything works from GitHub alone.
