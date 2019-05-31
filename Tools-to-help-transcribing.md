## [oTranscribe](https://otranscribe.com)

[Barend suggested](https://github.com/unicorn-meta-zoo/unicorn-meta-zoo.github.io/issues/2):

> For the [episode 3 transcript](https://github.com/unicorn-meta-zoo/unicorn-meta-zoo.github.io/wiki/How-do-we-grade-questions%3F-%5BTranscript%5D), I've been using [oTranscribe](https://otranscribe.com). It works pretty well!
> 
> Here's what I did:
> 
> 1. [Download the recording](https://dts.podtrac.com/redirect.mp3/unicorn-meta-zoo.github.io/episodes/question-grade.mp3)
> 2. Copy and paste the [transcript](https://github.com/unicorn-meta-zoo/unicorn-meta-zoo.github.io/wiki/How-do-we-grade-questions%3F-%5BTranscript%5D) (the rendered Markdown, not the source) into the document on the oTranscribe website.
> 3. Click "Choose an audio or video file" and upload the podcast audio.
>
> Let me know if anything is unclear. Happy transcribing!

## YouTube automatic transcription

The first step is to convert the audio into a video that YouTube will accept, which is quick an easy to do with [ffmpeg](http://ffmpeg.org/):

```
ffmpeg -framerate 1/5 -i E1.jpg -i why-podcast.mp3 -c:a copy -c:v libx264 why-podcast.mp4
```

The result isn't really a useful video, but it processes real quick
and does produce captions, which seem better than nothing. 
