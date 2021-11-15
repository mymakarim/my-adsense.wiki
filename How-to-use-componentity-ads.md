# Usage

### 1. Paste this script in the footer

```
const websitename = 'khabarnama.net'
function createAdImage(src, href) {
  let anchor = document.createElement('a')
  anchor.href = href + '?source=' + websitename
  anchor.target = '_blank'
  let el = document.createElement('img')
  el.src = src
  anchor.appendChild(el)
  return anchor
}
fetch('https://componentity-ads.herokuapp.com/ads?websites.name=' + websitename)
  .then(function (response) {
    // The API call was successful!
    if (response.ok) {
      return response.json()
    } else {
      return Promise.reject(response)
    }
  })
  .then(function (data) {
    // This is the JSON from our response
    console.log('MAP PLACES FIND THE NAME OF WEBSITE THAT MATCHES AND PRINTOUT THE SLOTS')
    data.map((item) => {
      let imagesrc = item.Image.url
      let ahref = item.href

      item.places.map((place) => {
        var GivenDate = place.to
        var CurrentDate = new Date()
        GivenDate = new Date(GivenDate)

        if (GivenDate >= CurrentDate && place.website.name === websitename) {
          console.log('IT IS NOT EXPIRED & IS KHABARNAMA')
          console.log('MAP SLOTS and put them in adslots')
          place.slots.map((slot) => {
            console.log('SLOT NAME: ', 'componentity-ads-' + slot.name)
            let adslot = document.querySelector('#componentity-ads-' + slot.name)
            if (adslot) {
              adslot.appendChild(createAdImage(imagesrc, ahref))
            }
          })
        } else {
          // 							console.log("EXPIRED OR IS NOT KHABARNAMA.NET");
          // 							console.log("WEBSITE NAME", place.website.name)
          // 			console.log("WEBSITENAME: ", websitename)
        }
      })
    })
  })
  .catch(function (err) {
    // There was an error
    console.warn('Something went wrong.', err)
  })

console.log('END AD: ----------------')

// 	adsense @mymakarim end

```
### 2. Specify your slots with 'componentity-ads-' prefix as following

```<div id="copmponentity-ads-SLUGOFYOURSLOT"></div>```
