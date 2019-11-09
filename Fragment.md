# fragment add
Create and link new fragment to the audio %a_id
* **Params**
  * `a_id=[int]` - id of audio you want to make fragment from
* **Success Response:**
  * **Content:** `id: [int]`
* **Error Response:**
  * **Content:** `none`
* **Sample Call:** fragment add 1
* **Notes**: use it only when you really need (for high perfomance)

# fragment remove
Delete fragment
* **Params**
  * `a_id=[int]` - id of fragment to delete
* **Success Response:**
  * **Content:** `none`
* **Error Response:**
  * **Content:** `none`
* **Sample Call:** fragment remove 1
* **Notes**: no way to recover!

# fragment crop
crops fragment
* **Params**
  * `f_id=[int]` - id of fragment to crop
  * `crop_from=[int]` - index of first millisecond
  * `crop_to=[int]` - index of last millisecond
* **Success Response:**
  * **Content:** `none`
* **Error Response:**
  * **Content:** `Invalid args`
* **Sample Call:** fragment crop 2 0 15
* **Notes**: use to remove begining or/and ending.

# fragment offset
sets fragment offset in global
* **Params**
  * `f_id=[int]` - id of fragment to set offset
  * `offset=[int]` - index of first sample
* **Success Response:**
  * **Content:** `none`
* **Error Response:**
  * **Content:** `none`
* **Sample Call:** fragment offset 2 100
* **Notes**: in global this fragment will start from offset, and end in crop_to - crop_off milliseconds

# fragment info
sets fragment offset in global
* **Params**
  * `f_id=[int]` - id of interesting fragment
* **Success Response:**
  * **Content:** `linked: [int];crop from: [int];crop to: [int];offset: [int];`
* **Error Response:**
  * **Content:** `Cannot find fragment by id`
* **Sample Call:** fragment info 2
* **Notes**: shows all you need to know about fragment

# fragment list
shows all fragments and audio id they are linked to
* **Params**
* **Success Response:**
  * **Content:** `Fragment: id: [int] linked audio: [int]`
* **Error Response:**
  * **Content:** `none`
* **Sample Call:** fragment list
* **Notes**: analogue to `ls` in linux but for fragments