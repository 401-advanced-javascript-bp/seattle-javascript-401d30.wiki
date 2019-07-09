[Introduction to React Native Deployments](https://medium.com/react-native-training/understanding-react-native-deployments-6e54157920b7)

Excerpt

**Tools**

Now that we know when to update and through what means, what tools are out there to make our life easier? There are other options out there but these are the ones that I feel give you the most bang for your buck and the ones I have extensive experience with.

**OTA Updates = CodePush**

CodePush is a tool developed by Microsoft to quickly and easily manage and update your production React Native JavaScript bundles. It’s easy to setup, easy to use, and it’s free.
It’s seriously incredible and will make your life easy. I would suggest that, even if you never intend to send an update OTA, you still configure CodePush to have as a last chance to fix a bug that made it to production.

**Native Updates = Fastlane**

Fastlane helps automate many of the repetitive tasks that come along with building the native app. You can think of it as a tool belt and in that tool belt are a variety of tools that handle different pieces of the native development puzzle.

**Continuous Integration = Bitrise/CircleCI**

Though a category I haven’t used much, once you’re ready to invest in total automation (beyond Fastlane) Bitrise and CircleCI are both great options. They allow you to automate the build & deployment process of your native app. No more waiting for the app to build on your machine, and you take the human error element out!
Though just a brief introduction to understanding React Native deployments, I hope it helped add clarity to the puzzle. If you’re interested in learning more about the deployment process and using tools like CodePush and Fastlane checkout my video course React Native to Production. It’s a video course dedicated to teaching you the ins and outs of deploying and managing your production React Native apps.


**Additional Resources:**

[Checklist to Deploy React Native to Production](https://medium.com/the-react-native-log/checklist-to-deploy-react-native-to-production-47157f8f85ed)

[React Native](https://facebook.github.io/react-native/docs/platform-specific-code)

[Apple Developer](https://developer.apple.com/)

[GooglePlay Console](https://play.google.com/apps/publish/signup/)

