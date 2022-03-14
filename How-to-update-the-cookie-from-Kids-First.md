# The Basic Process
Navigate to https://kf-api-fhir-service.kidsfirstdrc.org/metadata   
You will be asked to login with either a Google account or NIH corporate email. Note that registration in advance is not required.


![image1](https://user-images.githubusercontent.com/13512036/157039332-8f9ff374-1c78-464a-8469-d3dbccba26e1.png)


Upon logging in it will redirect back to the /metadata page:


<kbd><img src="https://user-images.githubusercontent.com/13512036/157039400-8e11b65b-81a8-4cee-993c-5e19b76c3aed.png" alt="image2"> </kbd>
<!-- this image needs a border, hence the hack above ![image2](https://user-images.githubusercontent.com/13512036/157039400-8e11b65b-81a8-4cee-993c-5e19b76c3aed.png) -->


From here you will want to open the developer tools for your particular browser, and possibly refresh the page to make sure the `AWSELBAuthSessionCookie-0` cookie is present. This is the value you’ll want to use going forward, to either update the GitHub repo or to set directly as a string in the body of the exercise. Screenshots of the steps as seen in various browsers are shown below.

### Jump to browser:
* [Chrome / Edge](#chrome--edge)
* [Firefox](#firefox)
* [Safari](#safari)

# Chrome / Edge
(Edge is based on Chrome, so the same instructions apply to both)

Hit F12 to open Developer Tools, you will see something similar to this (the panel may be on the right or on the bottom).
Open the Application Panel, which may be hidden in a menu:

<img width="932" alt="chrome1" src="https://user-images.githubusercontent.com/13512036/157041493-c3be5dc6-a3b0-45c2-928a-2397b94e7da7.png">

From the Application panel, expand Cookies on the left, then select the https://kf-api-fhir-service... option. You should see at least one cookie in the list:

<img width="685" alt="chrome2" src="https://user-images.githubusercontent.com/13512036/157041555-1df20305-78fd-498a-9739-068fd1a4b3c3.png">

If you see multiple cookies, you want the `AWSELBAuthSessionCookie-0` row:


![chrome3](https://user-images.githubusercontent.com/13512036/157041594-934033bb-233f-434e-bb98-9d8f69b13226.png)



To get the actual value of the cookie, right-click within the Value column and choose Edit “Value”. 

 
<img width="682" alt="chrome4" src="https://user-images.githubusercontent.com/13512036/157041608-e176a5b4-6d80-4363-9564-175558884ed7.png">


The field will then enter edit mode and select the value, which you can copy with Ctrl-C on Windows, Cmd-C on Mac, or Right-click and select Copy.
 
# Firefox

Hit F12 to open Developer Tools, you will see something similar to this:

![firefox1](https://user-images.githubusercontent.com/13512036/157041713-32b35333-4814-4a9e-bbfc-63158312d2f6.png)


Switch to the Network tab, then click Reload:

![firefox2](https://user-images.githubusercontent.com/13512036/157041732-3a5b53ce-6276-470a-b2d4-9daa4cb8a9bd.png)


The page will reload, and when it finishes you will see 2 rows in a table, click the first one and a new panel will appear on the right, click the Cookies tab: 
 
![firefox3](https://user-images.githubusercontent.com/13512036/157041737-76c9b3bb-33f2-4627-9e15-d1df8ffc4681.png)


Now you will see the cookie of interest:  

![firefox4](https://user-images.githubusercontent.com/13512036/157041744-efe5bf31-0f11-4ea3-bdd9-c5664159471d.png)


To actually get the value of the cookie, there are a couple options:
-	Click it once to get a text box view of the cookie, then Select All and Copy (either by right-clicking and choosing in the menu, or Ctrl-A then Ctrl-C on Windows, or Cmd-A then Cmd-C on Mac)
 
![firefox5](https://user-images.githubusercontent.com/13512036/157041761-12d34130-d0f3-4840-b32f-33ec49f16a47.png)

-	Right-click on the box and choose Copy:
 
![firefox6](https://user-images.githubusercontent.com/13512036/157041780-7a702431-71b2-4ee0-afd3-cc8176537007.png)

Note that this will also copy the name of the cookie along with the value, so wherever you paste it you will have to delete that part at the start.



 
# Safari
Note: first you must enable the Develop menu. If you don’t see the Develop menu in the menu bar, choose Safari > Preferences, click Advanced, then select “Show Develop menu in menu bar.”
 
![safari1](https://user-images.githubusercontent.com/13512036/157041799-6901b2bb-f689-417c-a21a-5bc7fab1169b.png)

Open up the Web Inspector by choosing Develop > Connect Web Inspector from the menu bar (or Cmd-Option-I)
 
![safari2](https://user-images.githubusercontent.com/13512036/157041809-bf8b5d53-2e26-48e6-a807-ab52c354b88c.png)


Then Choose the Storage tab, then Cookies:  
![safari3](https://user-images.githubusercontent.com/13512036/157041831-23d14ac8-649e-4a69-82a8-d6b1a54595d7.png)

There should only be one cookie, but you want the `AWSELBAuthSessionCookie-0` cookie if there are multiple. To get the value, right-click on it and choose Edit Value
 
![safari4](https://user-images.githubusercontent.com/13512036/157041853-2c5a6d97-e1ed-424f-b8ab-5d1bdfdac0a1.png)

Then in the popup the full value will be automatically selected, copy it with Cmd-C, or by right-clicking and choosing Copy
 
![safari5](https://user-images.githubusercontent.com/13512036/157041864-50c0a667-39fa-4b8a-afd5-f1043385e695.png)

# R: updating the cookie

[The R version of Exercise 2](https://github.com/mitre/fhir-exercises/blob/main/R/exercise_2.Rmd#L59) includes a URL that points to the cookie used for Kids First access. If the cookie at the default URL that's provided (`https://github.com/mitre/fhir-exercises/raw/main/kf_cookie.txt`) isn't up to date, you can post your own cookie:

1. Use the steps above to extract a working cookie from your web browser.
2. Go to <https://gist.github.com>, and sign in with your GitHub account.
3. Create a new "secret gist" with the contents of your cookie in a file called `kf_cookie.txt`. This will load a page like [this](https://gist.github.com/masnick/bb3419424109324d803323663eee63fa).
4. Click the "Raw" button on your cookie. This will load a page with a URL like `https://gist.githubusercontent.com/masnick/bb3419424109324d803323663eee63fa/raw/9c60ec798a62abadf68324c3b8e42d47c99c0817/kf_cookie.txt`.
5. Replace `kf_cookie_url <<- "https://github.com/mitre/fhir-exercises/raw/main/kf_cookie.txt"` with `kf_cookie_url <<- "https://gist.githubusercontent.com/masnick/bb3419424109324d803323663eee63fa/raw/9c60ec798a62abadf68324c3b8e42d47c99c0817/kf_cookie.txt"` in your RMarkdown file.

Note that the patch to `fhircrackr` may not work after `fhircrackr` is updated. If you are using `renv::restore()` to create your local environment, it should pin to the specific version of `fhircrackr` that matches the patch to avoid this problem.
