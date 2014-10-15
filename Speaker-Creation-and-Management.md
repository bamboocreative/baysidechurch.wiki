1. [About](#about)
2. [Add a Speaker](#add-a-speaker)
3. [Edit a Speaker](#edit-a-speaker)

----

### About

A **speaker** is stored as a `user` with the role of `author` in the Bayside database. For the sake of clarity, **speaker** will be used when referring to the front-end of the website as well as the subject of this documentation, while **user** will be used when referring to the backend of the website.

Speaker fields are displayed on various [devotional](https://github.com/bamboocreative/baysidechurch/wiki/Devotionals) and [weekend](https://github.com/bamboocreative/baysidechurch/wiki/Weekends) pages, and are used to denote the person delivering the related content.

The information displayed can consist of the following:

1. The speaker's first & last name (required).
2. A short biography about the speaker (optional).

--

### Add a Speaker
>To add a `User`, you must but a "Bayside Church" campus admin.

There are two parts to adding a speaker, they are separated into two separate processes below.

**Step one**
* Log into Wordpress and navigate to the "Bayside Church" campus.
* Click on **Users** in the sidebar, and then "add new".
* Locate the "Add New User" section.
* Enter a **username** (`firstnamelastname`) all lowercase.
* Enter an **email** (`firstnamelastname@baysideonline.com`) (doesn't need to be real).
* Change the **role** to `author`.
* Check the **Skip Confirmation Email** box.
* Click **Add new user**.

**Step Two**

Now that you've created a `user`, you need to change the way their name is displayed on the front-end as well as add optional information.
* Click on **Users** in the sidebar.
* Locate the `user` you just created and click **edit**.
* Fill out the **First Name** & **Last Name** fields.
* Change the **"Display name publicly as"** drop-down to the correct format (`First Name Last Name`).
* You may ad a Bio under **"Biographical Info"** — though it is optional.
* Click **Update User**

--

### Edit a Speaker
>To edit a `User`, you must but a "Bayside Church" campus admin.

* Log into Wordpress and navigate to the "Bayside Church" campus.
* Click on **Users** in the sidebar.
* Locate the `user` you wish to edit and click **edit**.
* The fields displayed on the front-end of the site are **Display name publicly as** and the **Biographical Info** fields.
* Click **Update User**