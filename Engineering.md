## 👍🏽

- The YouTube embeds won't be immediately placed. Rather, they'll be inserted when the user clicks on a video.
This is so that the scripts that come with the embed won't unnecessarily running.

- Content starts from the bottom of the phone so that it is easier to reach with thumb (Inspired by Samsung's One UI)

## 👎🏽
- Front end
  - All the components in just one folder
  - No tests
  - Very hard to use with a non-touch device

- Backend
  - Data is stored in files and entire file is read into the memory (without using streams)
  - All most all the code is in just one file
  - No tests
  - All available data is sent to the client (without pagination)
  - No rate limiting
  - Failed cron-job. ([Glitch blocked ping services](https://glitch.com/glimmer/post/ping-services))