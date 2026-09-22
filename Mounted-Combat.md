## Mounted Combat

Video walkthrough: [Mounted Combat in RMU](https://youtu.be/MIubMDSOplk?si=V4HGPM7WOuYypVay)

In order to mount a token the combat zone of the actor and the mount must overlap. If the actor is in combat then AP must be allocated to mount or dismount a token. The Token Hud will have a Mount or a Dismount button.

<img width="260" alt="combat_zone" src="https://github.com/user-attachments/assets/5329b181-76da-4b94-b05f-6d4b4c58237e" />

<img width="300" alt="mount_video" src="https://github.com/user-attachments/assets/de65154a-b071-4fc1-a73e-4cf2a40b5b9a" />

If more than 1 mount is overlaps with the actor's combat zone a dialog will appear allowing you to select which to mount.

<img width="300" alt="pick_mount" src="https://github.com/user-attachments/assets/06c712c7-a8e2-4468-8050-0d02ea6c1f50" />


### Details
* The mount must be the **same size or larger** than the rider - a smaller mount refuses with
  "Mount size must be same size or larger than rider".
* Riding a **larger** mount raises you above the ground fight: harder to reach, and you hold
  higher ground. A mount your **own size** does not raise you - but a mounted attacker still
  counts as having higher ground over an opponent on foot.
* Mount & Rider should both be in Combat Tracker 
* Rider & Mount will move at pace of Mount
* Action Menu for Mount (4 AP) and Dismount (4 AP) are in the movment group. During combat the Token Hud controls will only be available for Mount or Dismount after the mounting action is fully paid (4 AP).
* Attacks made by the rider at Jog+ pace while mounted will be at the mount size.
* Charge Pace is based on mounts total distance travelled. (rest by stopping movement).
* Attacks for the Rider will be at the Pace penalty of mount offset by skill in Mounted Combat.

### GM: skipping the AP cost
The GM can **Shift-click** the Mount or Dismount button on the Token HUD to skip the 4 AP
cost - handy for fixing a mis-booked action or for story moments (a beast throwing its rider,
a mid-fight rescue). Everything else still applies: reach, size, and the pace reset. Macros can
do the same with `{ force: true }` - see [[APIs and Macros]].

<img width="200" alt="hud" src="https://github.com/user-attachments/assets/3b184b9d-a8c5-4723-89b1-2eaa12890ca8" />

