Welcome to the Themis wiki! In this page, we clarify some important points.

### 1. Add new crash bugs into Themis

To add a crash bug into Themis, please check:

- If the app itself use ACRA (a crash reporting library, https://github.com/ACRA/acra), please disable ACRA to make sure when the target bug is triggered the stack trace of the bug will be dumped only one time. Otherwise, the stack trace may be dumped twice (one time by ACRA, and another time by AndroidRuntime). For disabling the ACRA, see the basic setup/usage of ACRA (https://www.acra.ch/docs/Setup). see [one concrete example](https://github.com/tingsu/ActivityDiary/blob/71bd0bb47eaecb28cfb52b64dfcd399cd3027f9a/app/src/main/java/de/rampro/activitydiary/ActivityDiaryApplication.java#L73) of using ACRA. For information, you can take a look at this reported issue ([#4](https://github.com/the-themis-benchmarks/home/issues/4)).

