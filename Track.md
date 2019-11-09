# track add
Creates track with name %name
* **Params**
  * `name=[string]` - name for new track
* **Success Response:**
  * **Content:** `none`
* **Error Response:**
  * **Content:** `none`
* **Sample Call:** track add piano
* **Notes**: choose simple, understandable names

# track remove
Removes track by %id
* **Params**
  * `id=[int]` - track's id
* **Success Response:**
  * **Content:** `none`
* **Error Response:**
  * **Content:** `Cannot find id`
* **Sample Call:** track remove 3
* **Notes**: you need to know id

# track link
Link %id track to %f_id fragment
* **Params**
  * `id=[int]` - track's id
  * `f_id=[int]` - fragment's id
* **Success Response:**
  * **Content:** `none`
* **Error Response:**
  * **Content:** `none`
* **Sample Call:** track link 4 6
* **Notes**: you can link only fragments(not audio)

# track unlink
Unlink %id track from %f_id fragment
* **Params**
  * `id=[int]` - track's id
  * `f_id=[int]` - fragment's id
* **Success Response:**
  * **Content:** `none`
* **Error Response:**
  * **Content:** `none`
* **Sample Call:** track unlink 4 6
* **Notes**: you cannot unlink twice :)

# track mute
Inverts state of mute
* **Params**
  * `id=[int]` - track's id
* **Success Response:**
  * **Content:** `none`
* **Error Response:**
  * **Content:** `Cannot find id`
* **Sample Call:** track mute 4
* **Notes**: you can do nothing or mute twice :)

# track mute
Inverts state of mute
* **Params**
  * `id=[int]` - track's id
* **Success Response:**
  * **Content:** `none`
* **Error Response:**
  * **Content:** `Cannot find id`
* **Sample Call:** track mute 4
* **Notes**: you can do nothing or mute twice :)