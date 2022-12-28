## Editing the Executive Board
Each E-Board member gets a component like this:
`<div class="col-4 col-md-3 col-lg-2 px-lg-3 text-center"><img class="w-100 mb-2" src="assets/img/members/Pratham_Gandhi.jpg" alt="" /><h2 class="eboard-name mb-0">Pratham Gandhi</h2><p>President</p></div>`

## Editing Active Members
Add the member information to `memberList.csv`, then add their photo (named like `First_Last.jpg`) to `assets/img/members`. **Make sure the photo is cropped to square.** The styling for this section is tricky, if you want to see the actual component you should inspect element and read the component on there. Finally: this is really annoying, but you can't see the Active Members section on local. You have to push your changes, wait for them to build, then go on the actual website. 

## Editing Companies
Just add a PNG to `assets/img/companies`, then add a `<li>` element to the carousel.

## Editing Historical Members
Add a component like this: `<div class="col-lg-2 col-md-6"><h2>Founders</h2></div><div class="col-lg-2 col-md-6"><p>Dhruv Baid<br />Shriya Bansal</p></div>`