Before we start, we would like to say that this tutorial is based on the [GitHub markdown guides](https://guides.github.com/features/mastering-markdown/)[1] and [adam-p/markdown-here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)[2]. We strongly recommend you to visit these pages for more information. Please, feel free to add new information here if you find it useful!

In this page, we will talk about how to create a GitHub page and how to edit it. Below you will find the list of topics addressed in this tutorial:
* <a href="#create"> How to create, edit, and add a new GitHub Wiki page </a>
* <a href="#topics"> How to add a topic/section title </a>
* <a href="#lists"> How to create ordered and unordered lists </a>
* <a href="#links"> How to create internal and external links </a>
* <a href="#tables"> How to add tables </a>
* <a href="#images"> How to add images </a>
* <a href="#anchor"> How to add anchor links </a>



<a id="create" />

## How to create, edit, and add new GitHub Wiki page

1. Create a new GitHub project on your GitHub account
2. Go to the project repository you have just created
3. Click on the "Wiki" tab that can be found in the menu bar
4. Now, click on the "Create the First Page" button

Check the image below:

[[images/create_wiki.png]]

After clicking on the "Create the First Page" button, you will see the following page (a page that you can edit):

[[images/edit_page.png]]

In the editing page, use the first input text field to add a title to your page. Add the main content in the second text area (the largest one). Note that this Wiki page use **Markdown** edit mode. 
After you finish editing, select the **preview** tab to view how your wiki page looks like. 

The "edit message" text field is used to add comments related to the edits you made to the page. Although it is optional, we highly recommend you to specify the changes made. As this is a collaborative Wiki, it is always good to know what was added/changed/removed and its reasons.

If you are satisfied with the appearance of your page, press the "Save Page" button. You may see something like the image below. 


[[images/edit_and_new_page.png]]

Congrats! You have just created your home/main page of your Wiki. Click on the "Edit" button to edit your home page or click on the "New Page" button to create a new Wiki page. The process to create and edit new pages are the same. 

<a id="topics" />

## How to add topics/sections

This is very easy! After creating a Wiki page, you can add some topics/sections to your Wiki. A topic/section is called here as Headings.

As in the HTML markup language, the headings size range from H1 (largest) to H6 (smallest). Here, the size of the headings is specified by the number of hashtags (#) used, e.g, "#" is equivalent to the H1 html tag and "######" is equivalent to the H6 tag. 

For example, the following code:

```html
# Title H1
## Title H2
### Title H3
#### Title H4
##### Title H5
###### Title H6
```
may result in the following sections/topics:
# Title H1
## Title H2
### Title H3
#### Title H4
##### Title H5
###### Title H6

Note that since there is a horizontal rule (line) after headings H1 "#" and H2 "##", we recommend you to use H1 and H2 for your main topic/section titles.


<a id="lists" />

## How to create ordered and unordered lists

There are two types of lists using the Markdown editing mode:
* The ordered list (1, 2, 3...N). It is often used when the items described follows a specific order.
* And, the unordered list (bullet list). It is often used when the items described does not follow a specific order or are equally important.

The code for the two lists is presented below:
```html
Ordered list:
1. Item 1
1. Item 2
1. Item 3

Unordered list:
* Item
* Item
* Item
```

This codes will generate the following output:

Ordered list:
1. Item 1
1. Item 2
1. Item 3

Unordered list:
* Item
* Item
* Item



<a id="links" />

## How to create internal and external links

Wikis may have two different types of links: 
* Internal links: Links that point to other pages within your Wiki; and,
* External links: Links that point to external pages, e.g., another Web site (e.g. Baidu, Wikipedia).

To create an internal link, it is necessary to specify it in two parts:
```html
[title/description of the link](relative path for the internal link)
```

For example, in this Wiki, we have at least these two other pages: "Home.md" and "The-Australian-National-University.md". Thus, to create a link to them, we need to write the following code:
```html
* [Text for Home link](Home)
* [Text for ANU link](The-Australian-National-University)
```

The output of this code is:
* [Text for Home link](Home)
* [Text for ANU link](The-Australian-National-University)

To create an external link, use the absolute URL address.
For example:
```html
* [Concept of programming framework in "zhihu"](https://www.zhihu.com/question/325988088)
```

The output will be:
* [Concept of programming framework in "zhihu"](https://www.zhihu.com/question/325988088)



<a id='tables' />

## How to add tables

Besides lists and links, you may also want to create tables in our Wiki.

The code for a sample table is:
```html
| Head 1        | Head 2        | Head 3        |
| :------------ |:-------------:| -------------:|
| left-aligned  | centered      | right-aligned |
| row 2  col 1  | row 2  col 2  | row 2  col 3  |
| row 3  col 1  | row 3  col 2  | row 2  col 3  |
```

The output will be:

| Head 1        | Head 2        | Head 3        |
| ------------- |:-------------:| -------------:|
| left-aligned  | centered      | right-aligned |
| row 2  col 1  | row 2  col 2  | row 2  col 3  |
| row 3  col 1  | row 3  col 2  | row 2  col 3  |



<a id="images">

## How to add images


Basically, there are two ways to add images to your Wiki.
The first is using the image URL. 
For example:
```html
![Alt text](image url)

Or, more specifically:

![Alt text](https://seofiles.s3.amazonaws.com/seo/media/cache/6b/0b/6b0b91e1e3f3cc4c4244d8d5b1740944.jpg)
```

The output for the code above will be:
![Alt text](https://seofiles.s3.amazonaws.com/seo/media/cache/6b/0b/6b0b91e1e3f3cc4c4244d8d5b1740944.jpg)[2]

Note that the file extension must be a valid one such as jpg, jpeg, png.

You can also upload your local images to your Wiki. It is a bit more complex than the first method, but safer as the image will be hosted on your Wiki and not on someone's else Web site (if they delete, the image will no longer be shown on your Wiki). 

To upload an image, you must clone the Wiki project to your local computer first. You can choose any path in your computer as the source folder for your project. After that, open the terminal/command-line in the source folder and type in:
```html
git clone project_url

To clone this wiki:

git clone https://github.com/bernardopnunes/SoftwareEngineeringSDUW.wiki.git
```

You can find your Wiki URL in your GitHub Wiki page. The URL is on the right side of the Wiki's page.

After cloning the project to your computer, you can **go to the project folder**, and type the following command in the terminal/command-line, to update your project:
```html
git pull project_url

If you are working with the course's Wiki, use the following command (be careful and be sure you are doing the right thing!):

git pull https://github.com/bernardopnunes/SoftwareEngineeringSDUW.wiki.git
```

After that, you will have the **newest** version of the project in your computer, you can add images to the project folder. We recommend you to create a folder specific for images (it will help to organize the files). For example, in this case, you can create a folder called "images" in your **project folder**. Then you can move any local image you want to the "images" folder.

Good! Now, we need to push the project back to the GitHub to upload all the images to your online Wiki. By doing this, we should open the terminal/command-line in the project folder and type the following command:
```html
git add .
git commit -m "Add images"
git push -u origin master
```

Now, we have uploaded the images into the GitHub wiki. To add the local images to the Wiki, we can just simply use the following command:
```html
[[your images path]]

In this case, the image name is "software_engineering.jpg" and it is in the images folder. Then, the code should be:

[[images/software_engineering.jpg]]
```

The image shown below is the same as the one used in the online example.
[[images/software_engineering.jpg|600px]][2]

However, we should obey the following rules for this operation:
* Please make sure the project is **up-to-date** before you adding the images to your local project folder.
* Please **do not make any changes** while someone is uploading images.



<a id="anchor" />

## How to add anchor links

When our wiki page is long, it could be difficult for visitor to locate the target section they want. In this case, we may want to add anchor links to the top of our wiki page, which can help visitor to jump to their target section of current wiki page quickly.

Below image shows the anchor link for anchor links of this wiki page:
[[images/anchor.png|width=420px]]

If you click one of the anchor link, you may notice that the page will jump to the corresponding section.
To achieve this, we can add a "anchor link" at the top of the page at first. Then we can add a kind of "flag" in the middle of the wiki page, which is the position you want the "anchor link" jump to. Normally , the "flag" will be set to the position which is above the target section/topic title.

For the code of the "anchor link":
```html
<a href="#link_name"> Text or description for the link </a>

For the anchor link of this section of this wiki page:

<a href="#anchor"> How to add anchor links </a>
```

And for the code of the "flag":
```html
<a id="link_name" />

For the flag of this section of this wiki page:

<a id="anchor" />
```

Please note that the "link_name" should be the same for one pair of "anchor link" and "flag".



## Reference
1. Guides.github.com. 2014. Mastering Markdown · Github Guides. [online] Available at <https://guides.github.com/features/mastering-markdown/> [Accessed 29 April 2020].
1. GitHub. 2017. Adam-P/Markdown-Here. [online] Available at: <https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet> [Accessed 29 April 2020].
1. (2020) [online] Available at: <https://www.ozassignments.com/solution/itech7410-software-engineering-methodology-proof-reading-services> [Accessed 29 April 2020].