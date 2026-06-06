## Description: <br>
Plays internet radio streams via Foobar2000 based on mood, selecting a genre and stream from the Internet Radio Music DB with playback controls and history support. <br>

This skill is ready for commercial/non-commercial use. <br>

## Publisher: <br>
[dynamicsalex](https://clawhub.ai/user/dynamicsalex) <br>

### License/Terms of Use: <br>
MIT-0 <br>


## Use Case: <br>
External users use this skill to start mood-based internet radio playback in Foobar2000, move between streams, stop or resume playback, and review or export listening history. <br>

### Deployment Geography for Use: <br>
Global <br>

## Known Risks and Mitigations: <br>
Risk: The skill controls Foobar2000 and makes network requests to internet radio stream URLs. <br>
Mitigation: Install only if local media-player control and outbound stream requests are acceptable; prefer database-backed streams and avoid untrusted custom stream URLs. <br>
Risk: Playback history is stored locally and may contain stream names, URLs, genres, timestamps, and notes. <br>
Mitigation: Review local history before sharing exports or the machine, and remove history entries that should not be retained. <br>
Risk: HTML history exports may include stream metadata from external sources. <br>
Mitigation: Avoid opening HTML exports created from untrusted stream metadata until exported fields are safely escaped; use CSV or JSON exports when appropriate. <br>


## Reference(s): <br>
- [ClawHub skill page](https://clawhub.ai/dynamicsalex/internet-radio-music-player) <br>
- [Declared homepage](https://clawhub.ai/skills/internet-radio-music-player) <br>


## Skill Output: <br>
**Output Type(s):** [Text, Shell commands, Files, Configuration] <br>
**Output Format:** [Plain text command results, local state JSON, and optional CSV, HTML, or JSON history exports] <br>
**Output Parameters:** [1D] <br>
**Other Properties Related to Output:** [Controls Foobar2000, makes stream availability requests, and stores playback history locally.] <br>

## Skill Version(s): <br>
2.3.1 (source: server release metadata; artifact frontmatter lists 2.3.0) <br>

## Ethical Considerations: <br>
Users should evaluate whether this skill is appropriate for their environment, review any generated or modified files before relying on them, and apply their organization's safety, security, and compliance requirements before deployment. <br>
