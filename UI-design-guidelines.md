## General guidelines for UI

***

Widely used design guidelines (across all platforms) are the ones from the [Norman and Nielsen group](https://www.nngroup.com/articles/ten-usability-heuristics/).

**Short summary**

1. **Visibility of system status**  
   → Keep users informed with timely feedback.

2. **Match between system and the real world**  
   → Speak the users' language. Use familiar icons and terms.

3. **User control and freedom**  
   → Offer "undo" and escape options. Let users recover from errors.

4. **Consistency and standards**  
   → Follow platform conventions (like iOS/Android gestures).

5. **Error prevention**  
   → Prevent problems before they occur (e.g., disable submit button if form is invalid).

6. **Recognition rather than recall**  
   → Make elements visible. Don’t force memory (e.g., keep navigation persistent).

7. **Flexibility and efficiency of use**  
   → Allow shortcuts and personalization for advanced users.

8. **Aesthetic and minimalist design**  
   → Avoid irrelevant or excessive content.

9. **Help users recognize, diagnose, and recover from errors**  
   → Use clear error messages that suggest a solution.

10. **Help and documentation**  
    → Provide support when needed, even if your app is intuitive.

We will try to follow it as much as possible.

## Mobile UI design

***

### Android

The most popular one is [Material Design Guidelines](https://m3.material.io/) by Google.
Gives a familiar feeling to andoid's user.

### IOS

The most popular one is [Apple’s Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/).
Gives a familiar feeling to IOS's user.

### Conclusion

* **Option 1: Material Design Across Both Platforms**  
  Use Google’s Material Design for a consistent, modern UI across Android and iOS, sacrificing some native feel on iOS.

* **Option 2: Platform-Native UI (Material on Android, HIG on iOS)**  
  Tailor the UI per platform to match native expectations, providing the best user familiarity but increasing design and development complexity.

* **Option 3: Custom Hybrid Design System**  
  Blend Material and HIG principles into a unified, brand-driven design system that works consistently across both platforms with selective native tweaks.

I think option 2 is way too complex and it's gonna be a mess. We cannot really do Option 3, as none of us use and iphone, we only have android's user habits. 
I would go for Option 1 for the beta version at least. And later we can go towards Option 2 or Option 3 for improvement.
Nonetheless we must keep in mind that initially we want the app to work for both OS -> this asks the question : how the fuck are we gonna develop an Iphone app and test it LOL (Reminder : we "never" used and Iphone and we don't have one).

## Design inspiration

***

We can have a look here, to "steal" good ideas of design : 
* https://mobbin.com/
* https://www.pttrns.com/

