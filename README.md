# WearerQuery

**Hand pose estimation in multi-person egocentric video** · Research preview

![An assembly task. ACE-Ego-Hand and ViDiHand2 place the wrist on a bystander's hand. WearerQuery locates the camera wearer's hand next to the keypad.](./preview.png)

In the assembly example, two people reach for the same keypad. The **solid mint box** marks the camera wearer's hand and the **dashed amber box** marks the other person's hand. Follow the **white ring** in each prediction. A plausible hand pose can still belong to the wrong person.

**[Watch the synchronized comparisons](https://rdxiaolu.github.io/WearerQuery/#video)** · [Explore the project](https://rdxiaolu.github.io/WearerQuery/) · English / 中文

## Video comparisons

Each column shows the same hand crop at the same instant. The clips play at quarter speed and use consecutive frames with saved predictions. Select **Inspect frame** to pause on the annotated moment, or step through the video one frame at a time. The observations below concern the marked frames.

| Clip (MP4) | Frame | What to look for |
|:--|:--|:--|
| [Electronics assembly](./clips/assembly.mp4) | 11 / 30 | Both baselines place the wrist on the pointing hand. WearerQuery locates the left hand holding the keypad. |
| [Component assembly](./clips/components.mp4) | 12 / 30 | ACE-Ego-Hand follows the bystander. ViDiHand2 matches the target box but misses the wrist. WearerQuery matches both. |
| [Food preparation](./clips/food-prep.mp4) | 16 / 18 | The wearer's right hand is on the left of the image. Only WearerQuery matches both its wrist and box. |

A predicted wrist can move outside the visible crop. The [still gallery](https://rdxiaolu.github.io/WearerQuery/#examples) lets you turn off the boxes and skeletons to inspect the underlying hand region. For offline viewing, download and extract the repository, keep the `clips` folder beside `index.html`, and open the HTML file in a browser.

## How WearerQuery works

1. **Locate each wearer hand.** A spatial prior for each side guides the hand query and all 21 joint queries toward the same hand.
2. **Reconsider the fingers.** Moving an entire pose can preserve someone else's grasp. At a proposed location, the model can transfer the original pose or estimate a fresh one from local image evidence.
3. **Select the hands together.** Ownership, geometry and appearance across the video help choose a compatible pair. The decoder retains its decision about which sides to report.

## WearerHands-Bench

The benchmark spans **1,206,401 frames** in **84 segments** totaling **11.16 hours**. Reviewers checked hand boxes and ownership on sampled frames. The evaluation asks whether the wrist and the projected hand box match **the same wearer hand**.

### When a bystander's hand is nearby

All 340 wearer targets in 337 frames count, including missed predictions. The last column uses the 284 frames with both wearer hands annotated. All values are percentages.

| Method | Correct wrist ↑ | Bystander wrist hit ↓ | Wrist + box ↑ | Coverage ↑ | Both wrists correct ↑ |
|:--|--:|--:|--:|--:|--:|
| ACE-Ego-Hand | 45.59 | 19.12 | 16.47 | 96.76 | 41.90 |
| HaWoR\* | 34.12 | 20.88 | 34.12 | 72.06 | 22.18 |
| MINT | 37.94 | 11.18 | 28.24 | 97.94 | 23.59 |
| ViDiHand2 | 45.00 | **6.18** | 40.88 | **100.00** | 31.34 |
| WiLoR\* | 50.59 | 12.94 | **49.71** | 85.88 | 39.08 |
| **WearerQuery** | **56.47** | 7.35 | 48.82 | 96.47 | **49.30** |

\* HaWoR uses observed camera-space tracks. WiLoR uses a separately trained ownership selector.

A correct wrist must fall exclusively in the target hand box. **Wrist + box** additionally requires an intersection over union of at least 0.5 with that same hand. Coverage records whether the method returned a prediction. The internal test split was used during early development.

### External evaluation

We evaluated the frozen model on the left view of 3,600 [EHLE](https://ropedia.github.io/EHLE/) clips without adaptation. Relative to ACE-Ego-Hand, wearer box recall increased from **64.25% to 69.90%**. The fraction of bystander boxes claimed as wearer hands also increased, from 1.58% to 2.45%, and keypoint recall fell from 13.55% to 9.11%. The external box metric and the wrist metric above count different errors.

## What's included

The preview contains three short, silent comparisons and seven selected stills, including a failure in the kitchen scene. All footage is limited to approved, low-resolution hand regions. The rotating hand is an illustration. The model implementation, weights, source recordings and complete annotations remain private.
