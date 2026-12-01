<div align="center">

# PROJECT SPACE DOTS

Step into a mixed-reality interpretation of **“The Moment”**, where thousands of astrophage particles come to life and fill your space.

*A personal mixed-reality project by Kevin Otten and Charlene van Lieshout.*

**Update · Now on Meta Quest 3, 3S and 2**

Space Dots was built for Apple Vision Pro, which still offers the best experience. The new Quest version was rebuilt in Unity. Quest 3 and 3S are recommended for the Quest version. Quest 2 uses a lighter Astrophage particle effect.

<p align="center">
  <a href="https://github.com/KevinOttenXR/Project-Space-Dots/archive/refs/heads/main.zip"><img src="Explainer%20content/download-vision-pro.png" alt="Vision Pro" width="190" height="56"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/KevinOttenXR/Project-Space-Dots/releases/download/quest-v1.0.0/space-dots-quest-1.0.0.apk"><img src="Explainer%20content/download-quest.png" alt="Quest" width="190" height="56"></a>
</p>

[Build and installation instructions](#build-and-run)

`Apple Vision Pro` · `visionOS` · `RealityKit` · `Meta Quest Unity`

---

<p align="center">
  <img src="Explainer%20content/Project_Spacedots_1.gif" alt="Space Dots - Vision Pro Simulator" width="720">
</p>

[About](#about-the-project) · [Showcase](#experience-showcase) · [Features](#features) · [Technology](#behind-the-experience) · [Build](#build-and-run) · [Film & Credits](#inspiration-assets--credits)

</div>

## About the project

I'm a huge fan of *Project Hail Mary*, and seeing it in IMAX was an incredible experience. When I saw Grace surrounded by astrophage in “The Moment” scene, I knew I wanted to recreate that feeling for Apple Vision Pro.

Together with **Charlene van Lieshout**, we created **Space Dots**. This personal side project combines the film scene with mixed-reality particles so you can relive Grace's encounter in your own surroundings.

Instead of simply watching the scene, you can experience the astrophage phenomenon in your own space.

## Features

### astrophage particle system

Four RealityKit emitters combine distant particles, two independently moving clusters, and larger foreground bokeh, adding up to roughly 24,800 particles at full steady-state emission. Particle size, colour, rotation, and noise vary to give the effect depth and motion.

<p align="center">
  <img src="Explainer%20content/Astropaghe_ZoomedOut.gif" alt="Astrophage particles filling a virtual gallery" width="720">
</p>

### Organic movement

The clusters drift and change shape independently. Variation in each particle's appearance helps create a cloud that feels continuous rather than static.

<p align="center">
  <img src="Explainer%20content/Project_Spacedots_Astropaghe.gif" alt="Space Dots - Vision Pro Simulator" width="720">
</p>

### Interactive Rocky models

Find Rocky models on the home screen and interact with them as part of the spatial experience. The move like they are in zero gravity. You can trow them away, but don't worry! They will come back to you. 

<p align="center">
  <img src="Explainer%20content/Project_Spacedots_Interaction.gif" alt="Space Dots - Vision Pro Simulator" width="720">
</p>

## Panel controls

- **Move the panel:** Look at it, pinch and hold, and move your hand. Push or pull to adjust distance.
- **Resize the panel:** Pinch with both hands and move them apart to enlarge it, or closer together to make it smaller.

<p align="center">
  <img src="Explainer%20content/Project_Spacedots_Controls.gif" alt="Space Dots - Vision Pro Simulator" width="720">
</p>

## Requirements

- A Mac with Xcode 26 or later and the visionOS SDK.
- Apple Vision Pro or the visionOS simulator.
- Internet access for the embedded YouTube clip.

Some spatial behaviour requires a physical Apple Vision Pro to evaluate fully.

## Build and run

### Apple Vision Pro

1. Clone or download this repository.
2. Open `Space Dots.xcodeproj` in Xcode.
3. Select the **Space Dots** target and open **Signing & Capabilities**.
4. Keep **Automatically manage signing** enabled and select your Apple Developer team. No team is configured in the repository.
5. Select Apple Vision Pro or an Apple Vision Pro simulator and run the **Space Dots** scheme.

### Meta Quest 3, 3S and 2

#### Install from SideQuest

1. Open the [Project Space Dots listing on SideQuest](https://sidequestvr.com/app/64446/project-space-dots).
2. Choose **Sideload** and follow the SideQuest prompts to install the app on your headset.
3. On your Quest, open **Unknown Sources** in the app library and launch **Space Dots**.

#### Install the GitHub APK manually

1. [Download the Quest APK from GitHub](https://github.com/KevinOttenXR/Project-Space-Dots/releases/download/quest-v1.0.0/space-dots-quest-1.0.0.apk).
2. Enable Developer Mode on your Quest, connect it to your computer via USB, and allow USB debugging if prompted.
3. In the [SideQuest desktop app](https://sidequestvr.com/setup-howto), choose **Install APK** and select the downloaded file. Then launch **Space Dots** from **Unknown Sources** on your Quest.

Playback requires internet access and depends on YouTube allowing the video to play in the app. Space Dots does not include a music player.

## Inspiration, Assets & Credits

Space Dots is an independent fan project inspired by *Project Hail Mary* (2026), based on the novel by Andy Weir.

This section brings together the original film, the book, the assets used in the experience, and the people behind the project.

### Original Film & Video

The Astrophage experience is inspired by **“Having A Moment”**, the scene in which Ryland Grace encounters astrophage.

Space Dots streams the original video published by Prime Video on YouTube. The video is not included in the app or repository.

**[Watch “Having A Moment” on YouTube](https://www.youtube.com/watch?v=vppn4gX0eUI)**

**Watch the film**

- [Prime Video](https://www.primevideo.com/detail/0J0SQMKFG51K9S3UTU9SDEMT7D)
- [Apple TV](https://tv.apple.com/nl/movie/project-hail-mary/umc.cmc.7jxdlxvz304lj3iwhtrhbe8fv)

**Read the original book**

- [Project Hail Mary by Andy Weir](https://www.amazon.com/dp/0593135229)

### 3D Models & Assets

Space Dots combines third-party 3D models adapted for Apple Vision Pro with custom-made assets and particle effects.

| Asset | Source / Credit |
| --- | --- |
| Rocky's 3D models | [Project Hail Mary – Amazon](https://www.amazon.com/salp/projecthailmary?hhf) |
| Blip-A ship (Rocky's ship) | ["Project Hail Mary Blip-A Ship in Xenonite" by Capisweb](https://makerworld.com/en/models/2854180-project-hail-mary-blip-a-ship-in-xenonite) on MakerWorld, licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Converted to USDZ (decimated to 160k triangles, xenonite material from the Rocky ship model); the converted model is shared under the same license. |
| Petrova Indicator | Original 3D model by Kevin Otten |
| Astrophage particle system | Custom RealityKit implementation by Kevin Otten |

*Third-party assets remain the property of their respective creators and are subject to their original license terms.*

<h2>Project Creators</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Kevin Otten</h3>
      <strong>Development & Technical Implementation</strong>
      <p>3D implementation, particle systems, RealityKit development and technical integration.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Charlene van Lieshout</h3>
      <strong>UX Design</strong>
      <p>Experience design, interaction concepts, visual design.</p>
    </td>
  </tr>
</table>

### Rights & Disclaimer

**Copyright © 2026 Kevin Otten. All rights reserved.**

The original Space Dots source code is publicly viewable. Copying, modifying or redistributing it requires prior permission, except where applicable law or separately licensed third-party components allow otherwise.

Space Dots is an independent, unofficial fan project. It is not affiliated with, sponsored by or endorsed by Amazon MGM Studios, MGM or Prime Video.

*Project Hail Mary*, its characters, film footage and associated intellectual property belong to their respective rights holders.

The original film clip is streamed from YouTube and is not redistributed with the app. Third-party 3D models remain subject to their creators' rights and applicable licenses.

---

<div align="center">
