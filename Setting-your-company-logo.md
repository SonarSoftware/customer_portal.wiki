Replacing the default Sonar logo with your company logo is easy. Your logo should be a transparent PNG file, and reasonably small for the best look and feel. Don't use a logo with too much height, or it may push down the login form.

To set your logo, remove the existing logo at `/usr/share/portal/public/assets/images/transparent_logo.png` and replace it with your own. If you have a logo on your website, for example, and you want to quickly download it to your customer portal, you can run the following commands:

1. `rm /usr/share/portal/public/assets/images/transparent_logo.png`
2. `cd /usr/share/portal/public/assets/images/`
3. `wget https://PATH_TO_YOUR_LOGO/your_logo.png`
4. `mv your_logo.png transparent_logo.png`

In steps 3 and 4, replace `PATH_TO_YOUR_LOGO` and `your_logo.png` with the appropriate filenames. You can also upload a file to your server using something like [FileZilla](https://filezilla-project.org/).