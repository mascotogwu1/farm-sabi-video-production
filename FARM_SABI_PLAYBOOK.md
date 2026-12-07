# Farm Sabi Video Production Playbook

**Agriculture Made Practical** | Nigeria-first agricultural education

This rebuild adapts the [original Your Voice, Your Video playbook](https://github.com/ai-playbooks/clonevoice-videosly-videoexpress-your-voice-videos) for Farm Sabi. Start with an idea or approved script, build silent clips in VideoExpress, assemble an editable project in Videosly where supported, and use CapCut Pro when the original ElevenLabs audio needs direct timeline placement.

## Choose the format

| Format | Starting length | Frame | Structure |
| --- | --- | --- | --- |
| Short, Reel or TikTok | 30-45 sec | 9:16 | Show the farm problem, demonstrate one action, give one takeaway |
| YouTube tutorial | 3-6 min | 16:9 | Problem, tools or setup, demonstration, common mistake, recap |
| Documentary | Follow approved narration | 16:9 | Opening question, farm footage, examples and a practical conclusion |

Film yourself for introductions, commentary and conclusions where available. Use close-ups for practical actions, such as checking fish feeding response, reading a harvest scale or inspecting a pepper seedling tray. Use generated footage for illustrations and continuity. Label realistic generated reconstructions where viewers could mistake them for footage of your own results. Confirm real weights, costs and yields against records before adding graphics.

## Production workflow

1. **Prepare the narration.** Write for speech in natural Nigerian English. Open with a specific problem and use a practical takeaway. Present the exact wording, timing and aspect ratio for review before a new generation. If a script is already approved, use it as written.
2. **Choose the voice route.** Use existing approved ElevenLabs audio as the timing master for approved projects. For new narration, use that voice if it is available and the exact wording is approved. If choosing the original playbook's CloneVoice route, use the explicitly displayed numeric ID of a completed authorized CloneVoice voice with the supported `clonevoice:<id>` selector. An ElevenLabs name or ID does not establish a CloneVoice mapping.
3. **Build the shot list.** Mark each narration cue and choose a visible action. Alternate wide context, hands at work, close-up detail and an on-camera beat where appropriate. Aim for 3-6 seconds per shot, adjusting to the actual read and complexity of the action. Keep an ordered record of scene, take, time range, media ID and narration cue. Preserve raw footage separately.
4. **Generate missing B-roll.** The upstream playbook uses VideoExpress  Create with AI  Create Video From Prompt. Confirm the current controls in the editor. Add the same unique tag to the image and motion prompts. Disable public gallery sharing before image and video generation, choose the correct aspect ratio, use silent video, and leave narration and lip sync off. Set a manual length where supported. Preview the take. Give replacements a new tag such as `FS-CAT-001-S02-T02`.
5. **Assemble.** Check Videosly's guide and usage. Look up each accepted clip with `videosly_find_media`, source `videoexpress`, and its tag. Use the returned `ve:` IDs in scene order with the live tool schema. Select readable captions and mute source clips where appropriate. For a supported new narration route, submit one composition, keep its project ID and poll on the suggested interval. Reconcile timeouts under the same idempotency key before resubmitting. For supplied audio, confirm that the available editor can place the exact recordings. If it cannot, place the original files on the CapCut timeline, mute draft narration, align the clips to the audio and generate captions from that track.
6. **Review and hand off.** Check the voice, first and last words, scene order, waveform sync, captions, aspect ratio and runtime. Keep captions clear of important actions and platform overlays. Correct Nigerian names, farm terms and any prices against the script. Reopen the editable project to verify fixes. Share the private project for review and export or publish only when requested.

See the [five-shot catfish pilot](examples/farm-sabi-catfish-feeding-log.md).

## Apply it to a two-part documentary

Keep the approved A/B sequence and the original recordings. Use the existing narration and storyboard as production inputs when you start that project. Build a clip map for each composition, spot-check the A/B transition, and place the original audio on the final timeline before trimming the visuals. Add shorter supporting shots during long narration beats while keeping a continuous voice track. Verify narration order and timing on the combined timeline before export.

