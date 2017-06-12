# Tutorials
If you are a member of ANRL, find out how to update various portions on the webpage here! <br>
If you have any questions, please leave a message in the Slack `#lab-website` channel.

# Contents:
- [Basic HTML and CSS](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#basic-html-and-css)
- [Announcements and News](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#announcements-and-news)
- [Team and Team Member Pages](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#team-and-team-member-pages)
- [Publication Page](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#publication-page)
- [Resources Page](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#resources-page)
- [Gallery](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#gallery)
- [Additional Information](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#additional-information)
<br><br>

## Basic HTML and CSS
You can view the W3 [page](https://www.w3.org/Style/Examples/011/firstcss.en.html) on basic HTML and CSS if you want to learn more.

<br>([Top](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#tutorials))

## Announcements and News
Announcements and News are located in both the `index.html` and `news.html` pages.
### `index.html` Page 
1\. Find the section labeled `<!-- start events -->`.

2a\. For the _Announcements_ portion, add information within the `<li></li>` tags, which are surrounded by corresponding `<ul></ul>` tags. Add the information to the **top** of the list For example,
~~~
<li>
  Your_announcement.
</li>
~~~~
2b\. For the _News_ portion, add information to the **top** of the list:	
~~~~
<li>
  <span class="date">Your_Date</span> Your_news.</span>
</li>
~~~~
within the `<ul></ul>` tags.

3\. Combined, the number of announcements and news items should not exceed 5. Remove items from the bottom of the announcement and/or news list(s).

### `news.html` Page
1\. Add information within the `<li></li>` tags, which are surrounded by corresponding `<ul></ul>` tags. Add to the **top** of each corresponding list. Do not remove any existing information unless it is inaccurate.

<br>([Top](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#tutorials))

## Team and Team Member Pages
### Creating your Personal Page
1\. Add a picture (about 600x600 size) to `project_root/assets/images/` named `your_name.jpg` (or `your_name.png`).

2\. Copy and paste an existing file in `project_root/people/`. You can use `ashkan.html` or `caleb.html` as references.

3\. Update your information as needed. Make sure to change your picture and name: 
`<div id="image-container"><img src="../images/people/your_name.jpg" alt="Your_Name" /></div>`. <br>
Make sure to also change the webpage title:
`<title>ANRL at UT Dallas | Your_Name </title>`, email address, and any other external links. <br>
If you add external anchor links (surrounded by `<a></a>` tags), make sure to add the `target="_blank"` attribute so that your anchor tags read: `<a href="https://a_website" target="_blank"></a>`.

### `team.html` Page
1\. Copy and paste an existing profile information "tile" from your respective section (_Ph.D_, _Master_, or _Undergraduate_):
~~~~
<div class="tile">
  <a class="member-link" href="people/your_name.html" target="_blank">
  <div class="item">
    <div class="image image-container" style="background-image:url(images/people/your_name.jpg)"></div>
    <div class="info">
      <section class="scrollable">
        <p>[Degree] student, Department of [Your_Department]</p>
        <p>Research Interest: [Your_research_interests]</p>
      </section>
    </div>
    <div class="name">[Your_Name]</div>
  </div>
  </a>
</div>
~~~~

2\. Make sure to update your picture: <br>
`<div class="image image-container" style="background-image:url(images/people/your_name.jpg)"></div>`.

3\. Try to keep your "about" information in the tile brief. You can add more information in your [personal page](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials/#creating-your-personal-page) located in `project_root/people/`.

<br>([Top](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#tutorials))

## Publication Page 
(Located in `publications.html`)
### Journals
Follow the following format within the table located in `<!-- start journal -->` and `<!-- start table wrapper -->`: <br>
(Note that following snipped should be within the `<tbody></tbody>` tags.)
~~~~
<tr>
  <td>
    Number
  </td>
  <td>
    <span itemprop="datePublished">
      Year_Published
    </span>
  </td>
  <td>
    <a href="dblp-author-link-if-found" itemprop="url" target="_blank">
      <span itemprop="name">
        Author_Name
      </span>
    </a>
    ,
    <a href="dblp-author-link-if-found" itemprop="url" target="_blank">
      <span itemprop="name">
        Author_Name
      </span>
    </a>
  </td>
  <td>
     <a href="google-scholar-link-to-journal" target="_blank">
       <span class="title" itemprop="name">
         Title_Of_Journal_Publication.
       </span>
     </a>
  </td>
  <td>
    <a href="dblp-link-to-journal-if-found" target="_blank">
      <span itemprop="isPartOf" itemscope="" itemtype="http://schema.org/Periodical">
        <span itemprop="name">
          Optical Switching and Networking
        </span>
      </span>
      <span itemprop="isPartOf" itemscope="" itemtype="http://schema.org/PublicationVolume">
        <span itemprop="volumeNumber">
          Volume_Number
        </span>
      </span>
    </a>
  </td>
</tr>
~~~~
If dblp links are not found, use Google Scholar, IEEE Xplore, or ACM links instead.

###
Conferences
Follow the following format within the table located in `<!-- start conference -->` and `<!-- start table wrapper -->`: <br>
(Note that following snipped should be within the `<tbody></tbody>` tags.)
~~~~
<tr>
  <td class="pub-number">Number</td>
  <td>
    <span itemprop="datePublished">2017</span>
  </td>
  <td>Authors_In_Order</td>
  <td>
    <a href="link-to-conference-publication" target="_blank">
      <span class="title" itemprop="name">
        Name_Of_Conference_Publication
      </span>
    </a>
  </td>
  <td>
    <a href="link-to-conference-for-publication" target="_blank">
      <span itemprop="isPartOf" itemscope="" itemtype="http://schema.org/Series">
        Conference [space] Year
      </span>
    </a>
  </td>
</tr>
~~~~

<br>([Top](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#tutorials))

## Resources Page
(Located in `resources.html`)<br>
**Note:** You can also link to lab members or web sources via `<a></a>` tags.

### Documents
1\. Upload your document to `project_root/resource/document/`.

2\. Within the `<tbody></tbody>` tags of the document table (under `<!-- document table -->`), add the following:
~~~~
<tr>
  <td><a href="https://docs.google.com/gview?embedded=true&url=https://anrlutdallas.github.io/resource/document/your_document_file" target="_blank">
  Name_Of_Your_Document [usually the document title]
  </a></td>
  <td>
    Short_Description_Of_Your_Document
  </td>
  <td><a href="/people/your_name.html" target="_blank">Your_Name</a></td>
  <td>Date_Uploaded [Mo. Day, Year]</td>
</tr>
~~~~

### Slides
1\. Upload your slides deck to `project_root/resources/slide/`.

2\. Within the `<tbody></tbody>` tags of the slides table (under `<!-- slides table -->`), add the following:
~~~~
<tr>
  <td><a href="https://docs.google.com/gview?embedded=true&url=https://anrlutdallas.github.io/resource/slide/IoT-fog=research%20Directions.pdf" target="_blank">
  Name_Of_Slides [usually the title]
  </a></td>
  <td>
    Description_Of_Slides
  </td>
  <td><a href="/people/your_name.html" target="_blank">Your_Name</a></td>
  <td>Date_Uploaded [Mo. Day, Year]</td>
</tr>
~~~~

<br>([Top](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#tutorials))

## Gallery
Upload you pictures to Flickr either under an existing album or new album. Albums are located under<br> 
`You > Albums` on the Flickr website.

<br><br>
~(Located in `team.html`)~

~1\. In the `team.html` page, create the following under the `<figure class="slider"></figure>` tags<br> 
(under `<!-- start mini gallery -->`):~ <br>
[The following is for reference only]
~~~~
<figure>
  <a href="flickr_album_link" target="_blank">
    <img src="link_to_your_image" alt>
    <figcaption>Your_Caption</figcaption>
  </a>
</figure>
~~~~

~2\. Upload you pictures to Flickr either under an existing album or new album. Albums are located under<br> 
`You > Albums` on the Flickr website.~

~3\. On the Flickr page, navigate to the page containing your album. In the "header" image, click on the share button (arrow curved right next to the book button). Replace `flickr_album_link` in step `1.` with the selected link. Close the dialog box.~

~4\. Within the album page, find a picture your would like to use in the carousel, and click on the image. You should be redirected to a Flickr page containing only a single image. Click on the download button (downward pointing arrow with an underline) and right click on a menu option that is at least 1000px in width. Then, select `copy link address`. Paste the link address, replacing `link_to_your_image` in step `1.`~

<br>([Top](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#tutorials))

## Additional Information
- When add links, make sure to include the `target="_blank"` attribute within the `<a></a>` tags.
- When adding information about lab members, documents, or publications, you can link to the referenced people or topics within `<a></a>` tags.

<br>([Top](https://github.com/anrlutdallas/anrlutdallas.github.io/wiki/Tutorials#tutorials))
