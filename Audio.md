# audio add
Load audio file from %path
* **Params**
  * `path=[string]` - where to load from
* **Success Response:**
  * **Content:** `none`
* **Error Response:**
  * **Content:** `none`
* **Sample Call:** audio add res\samples_16bit_48kHz\piano.wav
* **Notes**: on linux use '/'

# audio remove
Remove loaded file by %id
* **Params**
  * `id=[int]` - id of audio to delete
* **Success Response:**
  * **Content:** `none`
* **Error Response:**
  * **Content:** `none`
* **Sample Call:** audio remove 1
* **Notes**: when you delete first audio, others will have indexes -1

# audio info
Get info for %id audio
* **Params**
  * `id=[int]` - id of audio to delete
* **Success Response:**
  * **Content:** `size=[int]`
* **Error Response:**
  * **Content:** `Cannot find id`
* **Sample Call:** audio info 1
* **Notes**: size in samples

# audio list
List all loaded audio files and their id's
* **Params**
  * `None`
* **Success Response:**
  * **Content:** `Audio: id: [int] path: [string]`
* **Error Response:**
  * **Content:** `None`
* **Sample Call:** audio list
* **Notes**: anologe to `ls` in linux