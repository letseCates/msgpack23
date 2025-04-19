![streamline_header](https://github.com/makomori/streamline/blob/master/streamline_header.png)

# streamline

[![Version](https://img.shields.io/cocoapods/v/streamline.svg?style=flat)](http://cocoapods.org/pods/streamline)
[![License](https://img.shields.io/cocoapods/l/streamline.svg?style=flat)](http://cocoapods.org/pods/streamline)
[![Platform](https://img.shields.io/cocoapods/p/streamline.svg?style=flat)](http://cocoapods.org/pods/streamline)

## Usage
### How to present SHViewController
``` Swift
let imageToBeFiltered = UIImage(named: "targetImage")
let vc = SHViewController(image: imageToBeFiltered)
vc.delegate = self
self.present(vc, animated:true, completion: nil)
```

### SHViewControllerDelegate methods
``` Swift
extension ViewController: SHViewControllerDelegate {
    func shViewControllerImageDidFilter(image: UIImage) {
      // Filtered image will be returned here.
    }

    func shViewControllerDidCancel() {
      // This will be called when you cancel filtering the image.
    }
}
```

## Example

To run the example project, clone the repo, and run `pod install` from the Example directory first.

## Demo video
![streamline animation](https://github.com/makomori/streamline/blob/master/streamline_animation.gif)

## Requirements
- Swift3
- iOS 8.3+

## Installation

streamline is available through [CocoaPods](http://cocoapods.org). To install
it, simply add the following line to your Podfile:

```ruby
pod "streamline"
```
### Install manually
It requires a few things. Please follow the [steps](https://github.com/makomori/streamline/wiki/manual_install).


## Author

makomori, makomori26@gmail.com

## License

streamline is available under the MIT license. See the LICENSE file for more info.
