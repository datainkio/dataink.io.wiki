Site files are produced via [Eleventy (aka 11ty)](https://www.11ty.dev/). Templates are structured according to a loose interpretation of [Atomic Design](https://atomicdesign.bradfrost.com/chapter-2/).
## eleventyConfig
For kicks and giggles, here is a breakdown of the tweaks and additions I've made to 11ty's config file, mostly to make it play nice with Airtable:
### Media Filters
**youtube:** A filter that receives a string ID, title, and optional dimensions and returns an iframe displaying the video.

**imgURL:** A filter for pulling the URL for a given size of image from the string produced by the [eleventy-img plugin](https://github.com/11ty/eleventy-img). This is handy for when you want to use an image outside of the plugin's default picture element.

**stylePicture:** Another filter for negotiating with the eleventy-img plugin. It receives a picture element, a string specifying CSS for the picture element, and a string specifying CSS for the img contained within the picture element. This is particularly handy when you're working with something like Tailwind CSS and keeping style info inline.

### Copy Filters
**expand:** A filter that parses body text from Airtable looking for references to other records and responds based on type. This addresses one of the biggest weaknesses of Airtable as a CMS - namely, it isn't one. For example, there is no way to embed an image in body content as 
you might with a traditional CMS.

### Other Bits & Bobs
**figure:** Receives an image object and returns the picture element prepped and wrapped for display as a modal.