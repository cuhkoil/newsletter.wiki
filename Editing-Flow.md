#Editing Flow

> In this version, We will use Trello to collect most of the events information.

### Step 1 -- Create the Google form

* Create a google form in this directory: 

[Google Doc Folder](https://drive.google.com/drive/folders/0B8i0lKkzNhjsR2tFRjYzZlVNcjA)

Using the name similar to former one, e.g. **20151016**

* Add your form's information into [this form](https://docs.google.com/spreadsheets/d/1RXKzcnJhsm88-T-3DikGpRsOa1NJ8AVhMSHzPYaf8CI/edit?usp=drive_web). Before _published_, you can set the status to _preparing_.


#### **IMPORTANT**  

* You need to publish the form before going to next step. 
**HOWTO** --> In your form editor(google doc), you can find `publish to website` and press `publish`. And then you can find a link looks like 

> `https://docs.google.com/spreadsheets/d/1agyxKbKbzgNNprA0UqWSzesxnCjNAdERUzYZ0dkMObw/pubhtml`

* Here we need to know, each google form has one `unique id` for itself, the unique id is
 
> 1agyxKbKbzgNNprA0UqWSzesxnCjNAdERUzYZ0dkMObw
 
in the former example.

* With this id, we can create the item in `url` and `edit_url` columns, by copying from former one and replacing the id part.

> e.g. the **url** should have this form 
https://spreadsheets.google.com/feeds/list/1_CzoAvgYpX9BSUDZXNhAVQUfWG4DnX5NBSatpxQmyR4/od6/public/values?alt=json, the id part is **1_CzoAvgYpX9BSUDZXNhAVQUfWG4DnX5NBSatpxQmyR4**. And **edit_url** has the similar case.

***

### Step 2 -- Editing the Google form

* Find out the events information in [Trello -- Event](https://trello.com/b/5rNlh0iF/event) and [HK Tech Event](https://trello.com/b/tgQ1zReg/hk-tech-events), and put the useful information according to the requirements.

***

### Step 3 -- Change newsletter's status and render it

* After you finish the Google Form, you can change the status to `published` in `list.form`. Do remember to check the website [CUHKOIL Newsletter](http://cuhkoil.org/index.php/newsletter/). If you click the **GDoc**, it should redirect you to the Google Form.

* [This part will be done by Jonathan] Use python code to render the newsletter page, before upload it to the server. Finally everything will be ready for newsletter email.

***

### Step 4 -- Prepare newsletter and send it out

[Also done by Jonathan]