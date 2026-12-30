# Jenkins sends the build result to Webex

If `square(6)` returned 12, the code would still compile. The [unit test](tests/test_square.py) expects 36, so Jenkins would catch the mistake and try to send the failed build result to Webex.

For this class exercise the [Jenkinsfile](Jenkinsfile) checks out the source and compiles the [calculator](calculator.py) before running the tests in `tests/`. I put the [Webex script](notify_webex.py) in the `always` block so Jenkins attempts a notification even after a failed test.

Jenkins supplies the bot token and room ID at runtime. The notification includes the job name, build number and result. This exercise ends with the notification and never deploys the calculator.

## Run the four tests locally

From the repository root, use Python 3 and its standard library. This command sends no Webex messages.

```sh
python -m unittest discover -s tests -v
```
