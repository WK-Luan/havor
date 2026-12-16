# HaVoR

Official repository for the paper **"HaVoR: Video Hand Mesh Recovery via Spatiotemporal Decoupling"**.

<table>
  <tr>
    <th align="center">Office Documents</th>
    <th align="center">Carpenter Sanding</th>
    <th align="center">Piano Playing</th>
  </tr>
  <tr>
    <td><a href="assets/videos/office_documents_havor.mp4"><img src="assets/previews/office_documents_havor.gif" alt="Office documents demo" width="100%"></a></td>
    <td><a href="assets/videos/carpenter_sanding_havor.mp4"><img src="assets/previews/carpenter_sanding_havor.gif" alt="Carpenter sanding demo" width="100%"></a></td>
    <td><a href="assets/videos/piano_night_havor.mp4"><img src="assets/previews/piano_night_havor.gif" alt="Piano playing demo" width="100%"></a></td>
  </tr>
</table>

HaVoR is a video-based 3D hand mesh recovery method. Its lightweight decoder decouples spatial querying and temporal fusion: frame-wise cross-attention extracts image evidence from each frame, while inter-frame self-attention exchanges information among compact frame tokens. This design improves temporal consistency and robustness to occlusion with low decoding overhead.

## Code Release

The demo, evaluation, and training code, together with the model weights, will be released in this repository upon acceptance of the paper.
