<a id="top"></a>

**English**　·　[简体中文](README.zh-CN.md)

![AppleGuidelines](assets/cover.svg)

# App Store Review Field Guide

Find a rejection by topic, read the original review message and see how developers responded. These cases focus on the App Store in mainland China.

> [!NOTE]
> This independent archive includes older policies and personal observations. Check [Apple’s current guidelines](https://developer.apple.com/app-store/review/guidelines/) and local requirements before relying on age ratings, payment rules or licensing details.

<a id="guide-index"></a>

## Contents

| Submission and review | App categories | Payments and other topics |
| :--- | :--- | :--- |
| [Review process](#review) | [Live streaming](#live) | [Payments and IAP](#payments) |
| [Reviewer access](#access) | [Social apps](#social) | [Sign-in options](#login) |
| [Build and compatibility](#build) | [Blockchain](#blockchain) | [Hardware demos](#hardware) |
| [Privacy and permissions](#privacy) | [Finance](#finance) | [Games](#games) |
| [Design and metadata](#design) | [VPN](#vpn) | [Duplicate apps](#duplicates) |
| [Trust and distribution](#conduct) | [Lotteries and contests](#lottery) | [Account enforcement](#enforcement) |
| [Children](#kids) | [Shopping](#store) | [Official guidelines](https://developer.apple.com/app-store/review/guidelines/) |

**Find a guideline**　[2.1](#case-334) · [2.3.3](#case-379) · [3.1.1](#case-970) · [4.2](#case-258) · [4.3](#case-1082) · [5.1.1](#case-291)

---

<a id="review"></a>

## Review process

[简体中文](README.zh-CN.md#review) · [Back to contents](#guide-index)

<a id="case-7"></a>

### What happens after submission?

The author inferred three stages from submission outcomes. Apple’s internal checks and their order were never confirmed.

1. **Waiting for Review** — The build joins the queue.
2. **In Review** — The author suspected automated checks for launch failures, private APIs, flagged SDKs and matching assets, followed by a human review of interactions, content and the business model.
3. **Decision** — An accepted build moves toward release. If a rejection is vague, retrace the demo account’s steps using privacy-preserving diagnostics and ask which path failed.

<a id="case-29"></a>

### Metadata or binary?

The notes distinguish issues in the listing (then managed in iTunes Connect) from defects in the submitted build. Check the message before rebuilding. In the background location example below, editing every localized description was enough.

---

<a id="access"></a>

## Reviewer access

[简体中文](README.zh-CN.md#access) · [Back to contents](#guide-index)

<a id="case-33"></a>

### A dependency on QQ

Review stopped at launch because QQ was missing. Test sign-in on a clean device without social apps installed. The author suggested an independent account flow and Sign in with Apple.

<details>
<summary>Read the archived message</summary>

> **Guideline 4.2.3 - Design - Minimum Functionality**
>
> We were required to install QQ before we could use your app. Apps should be able to run on launch, without requiring additional apps to be installed. Next Steps — To resolve this issue, please revise your app to ensure that users can use it upon launch. If your app requires authentication before use, please use methods that can authenticate users from within your app.

</details>

<a id="case-116"></a>

### Demo credentials

Registration failed during review. Supply a working account with access to every feature being evaluated.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.1 - Information Needed**
>
> We have started the review of your app, but we were unable to successfully register for an in-app account. In order for us to review your app, please provide a demo account so that we may fully assess your app's features.Specifically, we need a company name to log in.

</details>

<a id="case-254"></a>

### SMS verification

A reviewer may have no local mobile number. Test the demo login from a fresh installation without relying on a code sent to a team member.

<a id="case-320"></a>

### Missing instructions

When a feature is hard to find, include the exact steps in Review Notes. The author used flowcharts and a video link to answer follow-up questions.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.1 - Information Needed**
>
> We have started the review of your app, but we are not able to continue because we need additional information about your app.

</details>

<a id="case-334"></a>

### Six questions about paid features

Prepare a short description of the product and its main features. Explain who pays, where purchases happen, which previous purchases are accessible and what unlocks without in-app purchase (IAP).

<details>
<summary>Read the archived message</summary>

> **Guideline 2.1 - Information Needed**
>
> We’re looking forward to completing the review of your app, but we need more information to continue.
>
> **Next Steps**
>
> Please provide detailed answers to the following questions in your reply to this message in App Store Connect:
>
> 1. What is the concept of the app?
>
> 2. What are the main features of the app?
>
> 3. Who are the users that will use the paid content and features in the app?
>
> 4. Where can users purchase the content and features that can be accessed in the app?
>
> 5. [Translated from the Chinese notes] Which previously purchased content and features can users access in the app?
>
> 6. What paid content, subscriptions, or features are unlocked within your app that do not use in-app purchase?

</details>

<a id="case-393"></a>

### Invitation-only registration

In this case, a mandatory invitation code blocked public registration. Explain the intended audience and check whether the distribution method fits it.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.3 - Performance**
>
> Your app arbitrarily restrict users by requiring invitation code to register, which is not allowed on the App Store.We’ve attached screenshot(s) for your reference.
>
> **Next Steps**
>
> Please revise your app to remove any functionality that limits who can use the app.

</details>

---

<a id="build"></a>

## Build and compatibility

[简体中文](README.zh-CN.md#build) · [Back to contents](#guide-index)

<a id="case-52"></a>

### Private APIs

Check the app and its dependencies for calls to undocumented APIs. The cited agreement restricted use to documented interfaces and their intended purposes.

<details>
<summary>Read the archived message</summary>

> **Guideline 3.3.1**
>
> Applications may only use Documented APIs in manner prescribed by Apple and must not use or call any private APIs.

</details>

<a id="case-66"></a>

### IPv6 connectivity

A reviewer encountered bugs on an iPad running iOS 12 over IPv6 Wi-Fi. Reproduce the network conditions. The author’s theory about differences between storefronts was unverified.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.1 - Performance - App Completeness**
>
> We discovered one or more bugs in your app when reviewed on iPad running iOS 12.0.0 on Wi-Fi connected to an IPv6 network.

</details>

<a id="case-102"></a>

### iPhone resolution on iPad

The author frequently received iPad screenshots. Check layout, text and controls at iPhone resolution on iPad.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.4.1 - Performance - Hardware Compatibility**
>
> We noticed that your app did not run at iPhone resolution when reviewed on iPad running iOS 12.0.0. Please see attached screenshots for details.

</details>

<a id="case-238"></a>

### Compatibility mode

A second report involved iOS 11.0.3. Walk through every interaction in compatibility mode, including screens behind login.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.4.1 - Performance - Hardware Compatibility**
>
> We noticed that your app did not run at iPhone resolution when reviewed on iPad running iOS 11.0.3. Please see attached screenshots for details.
>
> **Next Steps**
>
> To resolve this issue, please revise your app to ensure it runs as expected and displays properly at iPhone resolution on iPad. Even if your app was developed specifically for iPhone, users should still be able to use your app on iPad.)

</details>

<a id="case-627"></a>

### An iPad installation failure

Review flagged `UIRequiredDeviceCapabilities` in `Info.plist`. The team checked the settings and recorded a successful TestFlight install on a physical iPad. Review passed that evening after they shared the recording. The cause remained unclear.

<details>
<summary>Read the correspondence</summary>

> **Guideline 2.3 - Performance - Accurate Metadata**
>
> We were unable to install the app on iPad. The UIRequiredDeviceCapabilities key in the Info.plist is set in such a way that the app will not install on an iPad .
>
> **Developer reply**
>
> Dear app review team:
>
> Thank you for your patient work.
>
> We had tested our app on iPad and we had successfully installed the app on iPad. We recorded a video to show the installation process. The video url is xxxxx(youtube url).  Could you tell us the specific iPad model and system version which were unable to install our app. We will modify the app immediately. Thank you very much.
>
> Best wishes for you.

</details>

<a id="case-163"></a>

### Large downloads

Show the size of a substantial resource download before it begins so users can decide whether to proceed.

<a id="case-204"></a>

### Unfinished features

Finish or remove partial features. Look for stale “coming soon,” “test,” “beta” and “trial” text in the binary, icon, screenshots, previews, release notes and description.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.2 - Performance - Beta Testing**
>
> Your app appears to be a pre-release, test, or trial version with a limited feature set. Apps that are created for demonstration or trial purposes are not appropriate for the App Store.
>
> Please see attached screenshots for details.
>
> **Next Steps**
>
> To resolve this issue, please complete, remove, or fully configure any partially implemented features. Additionally, remove all references to "demo," "trial," "beta," or "test" in your app description, app icon, screenshots, previews, release notes, and binary.

</details>

<a id="case-224"></a>

### Update prompts

The update alert failed to open the app’s own App Store page. Check the destination and remove prompts that steer users to an unrelated download.

<details>
<summary>Read the archived message</summary>

> **Guideline 4.0 - Design**
>
> Your app includes an update button or alerts the user to update the app, but the update button or alert does not link directly to the app's page on the App Store.

</details>

<a id="case-429"></a>

### Executable downloads

The reviewer associated `itms-services` with installing executable code. Check distribution links and remove enterprise installation paths from the store build.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.5.2 - Performance - Software Requirements**
>
> During review, your app installed or launched executable code, which is not permitted on the App Store. Specifically, your app uses the itms-services URL scheme to install an app.

</details>

<a id="case-507"></a>

### Packaging scripts

The author kept enterprise packaging scripts separate from the App Store project to avoid confusion about the distribution channel.

---

<a id="privacy"></a>

## Privacy and permissions

[简体中文](README.zh-CN.md#privacy) · [Back to contents](#guide-index)

<a id="case-48"></a>

### Privacy policy

The author included a privacy policy for apps with accounts. Compare its description of data collection with what the app and its SDKs actually do.

<a id="case-134"></a>

### App Tracking Transparency

In this iOS 14.5 example, the privacy labels indicated tracking. The reviewer offered two paths. Correct inaccurate disclosures if there is no tracking, or request permission before collecting data for tracking and explain where the prompt appears.

<details>
<summary>Read the archived message</summary>

> **Guideline 5.1.2 - Legal - Privacy - Data Use and Sharing**
>
> The app privacy information you provided in App Store Connect indicates you collect data in order to track the user, including Emails or Text Messages, User ID, Purchase History, Phone Number, Precise Location, Email Address, Name, and Coarse Location. However, you do not use App Tracking Transparency to request the user's permission before tracking their activity.
>
> Starting with iOS 14.5, apps on the App Store need to receive the user’s permission through the AppTrackingTransparency framework before collecting data used to track them. This requirement protects the privacy of App Store users.
>
> **Next Steps**
>
> Here are two ways to resolve this issue:
>
> • If you do not currently track, or decide to stop tracking, update your app privacy information in App Store Connect. You must have the Account Holder or Admin role to update app privacy information.
>
> • If you track users, you must implement App Tracking Transparency and request permission before collecting data used to track. When you resubmit, indicate in the Review Notes where the permission request is located.

</details>

<a id="case-167"></a>

### Background location

Enable background modes only for features that use them. This reviewer requested an explanation of continuous GPS use and a battery warning in each localized description.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.16 Details**
>
> Multitasking Apps may only use background services for their intended purposes: VoIP, audio playback, location, task completion, local notifications, etc.
>
> Your app uses the Location Background mode but does not include the required "battery use" disclaimer in your Application Description.
>
> **Next Steps**
>
> Please add the following disclaimer to your Application Description:
>
> "Continued use of GPS running in the background can dramatically decrease battery life."
>
> Since your iTunes Connect Application State is Metadata Rejected, we do NOT require a new binary. To revise the metadata, visit iTunes Connect to select your app and revise the desired metadata values. Once you’ve completed all changes, click the “Submit for Review” button at the top of the App Information page.
>
> NOTE: Please be sure to make any metadata changes to all App Localizations by selecting each specific localization and making appropriate changes.)

</details>

<a id="case-291"></a>

### Camera purpose strings

Name the action the camera supports. For example, “Scan the QR code on your device to pair it with this phone.”

<details>
<summary>Read the archived message</summary>

> **Guideline 5.1.1 - Legal - Privacy - Data Collection and Storage**
>
> We noticed that your app requests the user's consent to access their camera but does not clarify the use of this feature in permission modal alert. It would be appropriate to elaborate on why your app is scanning QR code and taking pictures.)

</details>

<a id="case-612"></a>

### Photo library access

Explain what happens to the selected image. “Choose a photo for your profile” tells users more than “Allow photo access.”

<details>
<summary>Read the archived message</summary>

> **Guideline 5.1.1 - Legal - Privacy - Data Collection and Storage**
>
> We noticed that your app requests the user’s consent to access their photos but does not clarify the use of the photos in the applicable purpose string.

</details>

<a id="case-752"></a>

### Device fingerprinting

The author suspected an analytics SDK collecting CAID. The messages identified fingerprinting but did not confirm the vendor. Audit SDK behavior for combinations of device and usage data that create a unique identifier.

<details>
<summary>Read the archived message</summary>

> We found in our review that your app collects user and device information to create a unique identifier for the user's device. Apps that fingerprint the user's device in this way are in violation of the Apple Developer Program License Agreement and are not appropriate for the App Store. Specifically, your app uses algorithmically converted device and usage data to create a unique identifier in order to track the user. The device information collected by your app may include some of the following: sysctl, serviceSubscriberCellularProviders, NSFileSystemSize, isoCountryCode, and NSProcessInfo.
>
> We continue to find that your app collects user and device information to create a unique identifier for the user's device. Your app may be using some of the following API to create a unique identifier for the user's device: XX_FINGERPRINTING_METHODS_XX

</details>

---

<a id="design"></a>

## Design and metadata

[简体中文](README.zh-CN.md#design) · [Back to contents](#guide-index)

<a id="case-191"></a>

### A collection of links

Review found little functionality beyond web content. Identify a task users can complete in the app, such as scanning a code or importing a photo, where it serves a real need.

<details>
<summary>Read the archived message</summary>

> **Guideline 4.2.2 - Design - Minimum Functionality**
>
> We noticed that your app only includes links, images, or content aggregated from the Internet with limited or no native iOS functionality. Although this content may be curated from the web specifically for your users, since it does not sufficiently differ from a mobile web browsing experience, it is not appropriate for the App Store.

</details>

<a id="case-258"></a>

### Web wrappers and limited utility

The examples include a web wrapper and a resubmission with too little useful content. Test whether someone can complete a meaningful task from start to finish.

<details>
<summary>Read the archived message</summary>

> **Guideline 4.2.2 - Design - Minimum Functionality**
>
> We noticed that your app only includes links, images, or content aggregated from the Internet with limited or no native iOS functionality. Although this content may be curated from the web specifically for your users, since it does not sufficiently differ from a mobile web browsing experience, it is not appropriate for the App Store.
>
> **Guideline 4.2 - Design - Minimum Functionality**
>
> Thank you for your resubmission and making the changes. We found that the usefulness of your app is limited by the miniaml amount of content or features it includes. Specifically, your app only provides a code contest without other account-based or iOS user interactive features.)

</details>

<a id="case-88"></a>

### 5.8-inch screenshots

The submitted images did not show the app as it appeared on iPhone X. Check the screen shape and safe areas against the target device.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.3.3 - Performance - Accurate Metadata**
>
> Upon further review, your screenshot(s) for iPhone 5.8'' does not reflect the app in use on iPhoneX.

</details>

<a id="case-379"></a>

### Screenshots in use

Show the submitted build performing the advertised tasks. Compare the listing with what a new user can actually access.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.3.3 – Performance – Accurate Metadata**
>
> We noticed that your screenshots do not sufficiently reflect your app in use. Please see attached screenshots for details.

</details>

<a id="case-586"></a>

### 6.5-inch device frames

A 6.5-inch screenshot used the wrong device frame. The dimensions in this exchange refer to the iPhone XS Max generation.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.3.7 - Performance - Accurate Metadata**
>
> We noticed that your screenshots do not sufficiently reflect your app in use.
>
> Specifically, your 6.5-inch iPhone screenshots do not display the app in the correct device frame.
>
> **Next Steps**
>
> To resolve this issue, please revise your screenshots to ensure that they accurately reflect the app in use on the supported devices. For iPhone, you need a set of 5.5-inch display screenshots and for iPad, you need a set for 12.9-inch display. This set will be scaled appropriately down to other device sizes when viewed on the App Store in each territory.
>
> Note that 6.5-inch display assets for iPhone XS Max are optional, and can scale down to iPhone XR, iPhone XS, and iPhone X. Screenshots that include features like rounded corners or sensor housing should only be used for the 6.5-inch or 5.8-inch display.

</details>

<a id="case-305"></a>

### Search terms

Remove unrelated brand names and search terms from the app name and keywords. The author specifically flagged references to popular apps.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.3.7 - Performance**
>
> your app name to be displayed on the App Store includes keywords or descriptore, whitch are not appropriate for use in an app name. Specifically, the following words in your app name are considered keywords or descriptors: xxxxxxxx

</details>

<a id="case-457"></a>

### Subtitles

The team had appended a tagline to the name with a dash. Use the dedicated subtitle field and keep both fields descriptive.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.3.7 - Performance - Accurate Metadata**
>
> Your app name or subtitle to be displayed on the App Store includes keywords or descriptors, which are not appropriate for use in these metadata items. Specifically, the following words in your app name or subtitle are considered keywords or descriptors.

</details>

<a id="case-537"></a>

### Incomplete localization

Review flagged a mismatch between the intended markets and languages available in the app and listing. Check both, including screenshots.

<details>
<summary>Read the archived message</summary>

> **Guideline 4.0 - Design:**
>
> We noticed an issue in your app that contributes to a lower quality user experience than Apple users expect:
>
> • Your app and it's metadata has not been fully localized for its intended markets.

</details>

<a id="case-555"></a>

### A disputed icon

Review reported a duplicate icon. The designer sent a screenshot showing the original file’s creation date. Review resumed the next day and the app was released.

<details>
<summary>Read the correspondence</summary>

> **Guideline 4.3 - Design :**
>
> We noticed that your app icon is identical to the icons of other apps already submitted to the App Store.
>
> Apps that use the same icon make it difficult for users to find apps and are considered a form of spam.
>
> **Next Steps**
>
> To resolve this issue, please revise your app icon to ensure it is unique and does not duplicate the icon of another app.
>
> Please see attached screenshot for details.
>
> **Review team reply**
>
> Hello,
>
> Thank you for providing this information.
>
> We will continue the review, and will notify you if there are any further issues.
>
> Best regards,
>
> App Store Review

</details>

---

<a id="conduct"></a>

## Trust and distribution

[简体中文](README.zh-CN.md#conduct) · [Back to contents](#guide-index)

<a id="case-80"></a>

### Artwork and trademarks

Check rights to emoji artwork, logos and film stills. The notes link to a [Chinese article on emoji artwork](https://www.feng.com/iPhone/news/2018-02-05/_696078.shtml) and [Apple’s trademark guidelines](https://www.apple.com/legal/intellectual-property/guidelinesfor3rdparties.html).

<a id="case-511"></a>

### Font licensing

The author cited a [dispute involving Microsoft YaHei](https://baijiahao.baidu.com/s?id=1580761271561083959&wfr=spider&for=pc). Keep records of the rights to embed and distribute fonts.

<a id="case-647"></a>

### File sharing

A reviewer flagged a category associated with unauthorized sharing. Explain the source of the files and how distribution rights are handled.

<details>
<summary>Read the archived message</summary>

> **Guideline 5.2.3 - Legal - Intellectual Property**
>
> Your app falls into a category of apps that is often used for illegal file sharing.

</details>

<a id="case-282"></a>

### Review-specific behavior

A network call changed the experience during review. Remove review-specific logic and make every submitted feature accessible to reviewers.

<details>
<summary>Read the archived message</summary>

> Specifically, this app still includes a network call which causes it to behave differently during review.  It would be appropriate to remove any review check related content found in the network traffic to ensure that all features and functions in the app are visible and fully accessible during review.

</details>

<a id="case-515"></a>

### Hidden purchases

A policy notice cited both hidden functionality and an alternative payment route. Resolve both issues and disclose the full purchase flow.

<details>
<summary>Read the archived message</summary>

> Performance - 2.3.1 & Business - 3.1.1
>
> Your app contains hidden features that enable users to purchase content by means other than in-app purchase API.

</details>

<a id="case-413"></a>

### Rating prompts

The author contrasted requests for five stars or diamonds in exchange for a review with a neutral request for feedback. Avoid steering the score or offering rewards.

<a id="case-443"></a>

### Referral incentives

The reviewer distinguished the sender from the recipient. In this example, the recipient was offered digital rewards for downloading or registering.

<details>
<summary>Read the archived message</summary>

> **Guideline 3.2.2 - Business - Other Business Model Issues - Unacceptable**
>
> We noticed that your app incentivizes referrals in order to sign up new users. While rewarding the invitation sender with points or other digital content is acceptable, the person receiving the invitation should not receive any rewards for downloading or registering an account to use your app.

</details>

<a id="case-726"></a>

### Third-party mini programs

Review objected to promoting mini programs from another app. Check whether users can complete the core task without installing a separate client.

<details>
<summary>Read the archived message</summary>

> **Guideline 3.2.2 - Business - Other Business Model Issues - Unacceptable**
>
> We noticed that your app includes an interface that displays or promotes mini programs for third-party apps, which is not appropriate for the App Store.
>
> **Next Steps**
>
> To resolve this issue, please remove any features in your app that promote programs for third-party apps.

</details>

<a id="case-748"></a>

### TestFlight growth

The author observed an account investigation after rapid growth in a public beta. The notes establish no threshold or causal link.

---

<a id="kids"></a>

## Children

[简体中文](README.zh-CN.md#kids) · [Back to contents](#guide-index)

<a id="case-130"></a>

### Children’s personal data

The notes raise the issue of explicit parental consent for collecting personal information from children under 13.

<a id="case-800"></a>

### Analytics and advertising

Review identified analytics, ads and potential sharing of personal or device data in a Kids Category app. Inspect third-party SDKs and describe the intended audience accurately.

<details>
<summary>Read the archived message</summary>

> **Guideline 1.3 - Safety - Kids Category**
>
> We noticed that your Kids Category app includes analytics, advertising and collects, transmits, or has the ability to share personal information or device information with third parties.

</details>

---

<a id="live"></a>

## Live streaming

[简体中文](README.zh-CN.md#live) · [Back to contents](#guide-index)

<a id="case-816"></a>

### Filing records

For a live video service in China, review requested a public security filing record and a scanned Internet Cultural Business License. The author speculated about a three-day filing deadline. The message itself only requested evidence.

<details>
<summary>Read the archived message</summary>

> **Guideline 5. 2.1 Legal: Intellectual Property - General**
>
> 5.2.1 - Legal - Intellectual Property
>
> Your app facilitates, enables, or encourages live video chat or performance (网络直播/表演/秀场), but you haven’t provided the appropriate documentation for the services in your app.
>
> **Next Steps**
>
> To resolve this issue, please complete the following:
>
> — Provide a copy of your filing record with the China Public Security Bureau (公安机关互联网备案信息).
>
> Resources
>
> To provide documentation:
>
> • Log in to App Store Connect
>
> • Click on "My Apps"
>
> • Select your app
>
> • Click on the app version on the left side of the screen
>
> • Scroll down to "App Review Information"
>
> • Attach the scanned copy of your Internet Cultural Business License (网络文化经营许可证) in the "Attachment" section
>
> • Click "Save"
>
> Once this information is available, please reply to this message in Resolution Center, and we can continue with our review.

</details>

<a id="case-846"></a>

### Age rating

The author recorded a 17+ rating for live streaming apps at the time.

---

<a id="social"></a>

## Social apps

[简体中文](README.zh-CN.md#social) · [Back to contents](#guide-index)

<a id="case-852"></a>

### Blocking and reporting

The author highlighted blocking and reporting for photo sharing, social networking and dating apps.

<a id="case-856"></a>

### Two demo accounts

Provide two active accounts to demonstrate interactions between users. Include any sample QR codes, hardware or other resources needed to reproduce them.

<details>
<summary>Read the archived message</summary>

> **Guideline 2.1 - Information Need**
>
> Provide an active demo account and login information, plus any other hardware or resources that might be needed to review your app (e.g. a sample QR code)

</details>

---

<a id="blockchain"></a>

## Blockchain

[简体中文](README.zh-CN.md#blockchain) · [Back to contents](#guide-index)

<a id="case-874"></a>

### Account architecture

The author recorded a centralized account system for the China storefront. No review message or rationale accompanied this observation.

---

<a id="finance"></a>

## Finance

[简体中文](README.zh-CN.md#finance) · [Back to contents](#guide-index)

<a id="case-880"></a>

### Qualifications

The author prepared evidence of the provider’s qualifications for wealth management products.

<a id="case-884"></a>

### Developer identity

The notes connect the product name with the registered developer identity. Explain the relationship if the names differ.

---

<a id="vpn"></a>

## VPN

[简体中文](README.zh-CN.md#vpn) · [Back to contents](#guide-index)

<a id="case-890"></a>

### Review reference

The original points to section 5.4 of the [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/#vpn-apps).

<a id="case-894"></a>

### Mainland China

The author flagged value-added telecommunications licensing for VPN providers and linked to a [Chinese account of VPN removals](https://zh.wikipedia.org/wiki/中国区App_Store下架VPN应用事件).

---

<a id="lottery"></a>

## Lotteries and contests

[简体中文](README.zh-CN.md#lottery) · [Back to contents](#guide-index)

<a id="case-900"></a>

### Online lottery sales

The notes describe restrictions on online lottery sales in mainland China.

<a id="case-904"></a>

### Update history

The author reported that several lottery apps could no longer ship updates in 2018.

<a id="case-908"></a>

### Contest disclosures

A rejection cited a missing statement that Apple had no involvement and a 17+ rating issue. The notes also flag competitions involving Apple products as prizes.

<details>
<summary>Read the archived message</summary>

> **Guideline 5.3.2 - Legal - Gaming, Gambling, and Lotteries**
>
> Your app includes a contest or sweepstakes, but it does not indicate the Apple is not involved in any way with the contest or sweepstakes. Also. it does not enforce an app age rating of 17+.

</details>

---

<a id="store"></a>

## Shopping

[简体中文](README.zh-CN.md#store) · [Back to contents](#guide-index)

<a id="case-924"></a>

### Digital goods

The author used IAP for virtual goods consumed inside the app.

<a id="case-928"></a>

### Cross-app redemption

The notes flag virtual items purchased in one app and redeemed in another. Document where each item can be used.

<a id="case-932"></a>

### Physical goods

The examples used cards, WeChat Pay or Alipay for physical products.

---

<a id="payments"></a>

## Payments and IAP

[简体中文](README.zh-CN.md#payments) · [Back to contents](#guide-index)

<a id="case-471"></a>

### Accounts and purchases

The author tracked consumable balances by app user ID and distinguished them from non-consumable purchases tied to an Apple account. The actual rejection concerned forced personal registration for a purchase that needed no app account.

<details>
<summary>Read the archived message</summary>

> **Guideline 5.1.1 - Legal - Privacy - Data Collection and Storage**
>
> We noticed that your app requires users to register with personal information to purchase non account-based in-app purchase products, whitch does not comply with the App Store Review Guidelines.

</details>

<a id="case-485"></a>

### Virtual currency names

The label “yuan” made virtual credits sound like real money. Give the credits a distinct name and separate the quantity from the price.

<details>
<summary>Read the archived message</summary>

> **Guideline 1.1.6 - Safety - Objectionable Content**
>
> We noticed that your app's in-app purchase products are labeled as 元, which could confuse and mislead users into believing they are purchasing a real currency.
>
> **Next Steps:**
>
> to avoid potential user confusion, please revise your app so that your in-app purchase product names or labels are distinct from any real-world currencies.

</details>

<a id="case-503"></a>

### Linked websites

The author checked support and marketing pages for external top-ups, purchase instructions and references to other platforms. Check the rules for the relevant storefront before deciding how to present links.

<a id="case-783"></a>

### High-priced items

A reviewer asked whether a large USD price was intentional. Be ready to explain the quantity, use case and pricing rationale.

<details>
<summary>Read the archived message</summary>

> **Guideline 3.0 - Business**
>
> We began our review, but we are unable to continue because we need additional information about your app.
>
> Specifically, can you confirm that xxx USD is the intended price of your in-app purchase product, xxx⾦币? Additionally, please explain what factors led you to choose this pricing. Once we receive your confirmation, we will continue our review. If there's additional information you'd like to provide, please include it in your response to this message in Resolution Center.

</details>

<a id="case-938"></a>

### Subscription terms

The reviewer could not find a working Terms of Use link. The reply distinguished between linking the standard EULA in the description and supplying a custom agreement through App Store Connect.

<details>
<summary>Read the archived message</summary>

> **Guideline 3.1.2 - Business - Payments - Subscriptions**
>
> We noticed that your app did not meet all the terms and conditions for auto-renewing subscriptions, as specified in Schedule 2, section 3.8(b) of the Paid Applications agreement.
>
> We were unable to find the following required item(s) in your app's metadata:
>
> – A functional link to the Terms of Use (EULA)
>
> **Next Steps**
>
> To resolve this issue, please add this missing information. If the above information is present, please reply to this message in App Store Connect to provide details on where to locate it.
>
> If you are using the standard Apple Terms of Use (EULA), you will need to include a link to the Terms of Use in your App Description. If you are using a custom EULA, add it in App Store Connect.

</details>

<a id="case-970"></a>

### Unlock codes

This app unlocked paid functionality with invitation codes. The reviewer also listed license keys, transfer codes, AR markers and QR codes as examples of alternate unlock mechanisms.

<details>
<summary>Read the archived message</summary>

> **Guideline 3.1.1 - Business - Payments - In-App Purchase**
>
> Your app unlocks or enables additional functionality with mechanisms such as promo codes, data transfer codes, license keys, augmented reality markers, or QR codes, which is not appropriate for the App Store.
>
> Invitation code
>
> **Next Steps**
>
> To resolve this issue, please remove this feature from your app.

</details>

<a id="case-996"></a>

### Creator tips

The author described red envelopes and virtual gifts. The reviewer focused on whether a payment was tied to digital content or services and requested IAP for those transactions.

<details>
<summary>Read the archived message</summary>

> **Guideline 3.1.1 - Business - Payments - In-App Purchase**
>
> We noticed that your app allows users to "tip" the digital content creators in your app with a mechanism other than the in-app purchase API, which is not appropriate for the App Store.
>
> **Next Steps**
>
> To resolve this issue, please revise your app to use the in-app purchase API to pay for these sorts of transactions. Please note that while guideline 3.2.1(vii) of the App Store Review Guidelines allows individual users to give a monetary gift to another individual user without using in-app purchase, that gift must not be connected to or associated at any point in time with receiving digital content or services.
>
> While the payment system that you have included may conduct the transaction outside of the app, if the purchasable content, functionality, or services are intended to be consumed within the app, they must be purchased through in-app purchase - unless it is of the type referenced in guideline 3.1.3 of the App Store Review Guidelines.

</details>

---

<a id="login"></a>

## Sign-in options

[简体中文](README.zh-CN.md#login) · [Back to contents](#guide-index)

<a id="case-667"></a>

### Social login

The cited version of guideline 4.8 discussed an equivalent Sign in with Apple option for apps relying exclusively on social or third-party login for the primary account.

<details>
<summary>Read the archived message</summary>

> 4.8 Sign in with Apple: Apps that exclusively use a third-party or social login service (such as Facebook Login, Google Sign-In, Sign in with Twitter, Sign In with LinkedIn, Login with Amazon, or WeChat Login) to set up or authenticate the user’s primary account with the app must also offer Sign in with Apple as an equivalent option.

</details>

<a id="case-677"></a>

### Button placement

Review found the Apple option hard to locate. Put equivalent options together on the login screen and give them comparable size and prominence.

<details>
<summary>Read the archived message</summary>

> **Guideline 4.0 - Design**
>
> Your app offers Sign in with Apple as a login option but does not use the appropriate Sign in with Apple button design, placement, and/or user interface elements. Specifically:
>
> • Sign in with Apple is not displayed in the app as an equivalent option for logging in. Sign in with Apple buttons should have a similar design as the buttons for other log in options, and the button should not be placed on separate pages or otherwise hidden.
>
> **Next Steps**
>
> Please revise the Sign in with Apple buttons in your app so that they are compliant with the App Store Review Guidelines and the Sign in With Apple Human Interface Guidelines.
>
> Resources
>
> For information on implementing Sign in with Apple in your app:
>
> • Review Displaying Sign in with Apple Buttons if your sign in process happens in a browser.
>
> • Review the Sign in with Apple Human Interface Guidelines for an overview of design and formatting recommendations for Sign in with Apple.
>
> Please see attached screenshot for details.

</details>

<a id="case-763"></a>

### Guest access

Review objected to registration for features independent of an account. The author considered a Skip button and ultimately removed mandatory login.

<details>
<summary>Read the archived message</summary>

> **Guideline 5.1.1 - Legal - Privacy - Data Collection and Storage**
>
> We noticed that your app requires users to register with personal information to access non account-based features. Apps cannot require user registration prior to allowing access to app content and features that are not associated specifically to the user.
>
> **Next Steps**
>
> User registration that requires the sharing of personal information must be optional or tied to account-specific functionality. Additionally, the requested information must be relevant to the features.Please see attached screenshot for details.

</details>

<a id="case-1024"></a>

### After Sign in with Apple

The app still required a phone number after authentication. The author suggested making unrelated profile fields such as phone number, gender and date of birth optional.

<details>
<summary>Read the archived message</summary>

> **Guideline 5.1.1 - Legal - Privacy - Data Collection and Storage**
>
> We noticed that your app requires users to register or log in to access features that are not account-based.
>
> Specifically, we were required to provide phone number after using Sign in with Apple.）

</details>

---

<a id="hardware"></a>

## Hardware demos

[简体中文](README.zh-CN.md#hardware) · [Back to contents](#guide-index)

<a id="case-1042"></a>

### A reachable recording

The author shared a YouTube link showing the app interacting with its accessory. Check that the reviewer can open the link.

<a id="case-1046"></a>

### Real devices

Film a physical iPhone and the connected equipment together so the reviewer can see the effect of each action.

<a id="case-1050"></a>

### Full walkthrough

Cover features available before and after login. Show the equipment responding throughout the demonstration.

---

<a id="games"></a>

## Games

[简体中文](README.zh-CN.md#games) · [Back to contents](#guide-index)

<a id="case-661"></a>

### Historical age ratings

The author flagged gambling and violence. The narrower notice below concerned frequent or intense simulated gambling and took effect on August 20, 2019.

<details>
<summary>Read the archived message</summary>

> In an effort to open up additional opportunities for developers, we’ve worked with the government of the Republic of Korea on making more apps available on the App Store in the Republic of Korea. And to ensure that our global age rating system continues to help make the App Store safe for kids, apps that feature Frequent/Intense Simulated Gambling will be rated 17+ in all countries and regions starting August 20, 2019.

</details>

<a id="case-1058"></a>

### Publishing documents

For mainland China, the notes list software copyright documentation, a game publication approval number and an online cultural business permit number.

<a id="case-1062"></a>

### Minors

The notes highlight playtime and anti-addiction controls for minors in online games.

<a id="case-1066"></a>

### Promotions in games

The author placed a statement on the event page explaining that Apple had no involvement in the promotion.

<details>
<summary>Read the archived message</summary>

> **Guideline 5.3.2 - Legal - Gaming, Gambling, and Lotteries**
>
> Your app includes a contest or sweepstakes, but it does not indicate the Apple is not involved in any way with the contest or sweepstakes.

</details>

---

<a id="duplicates"></a>

## Duplicate apps

[简体中文](README.zh-CN.md#duplicates) · [Back to contents](#guide-index)

<a id="case-1082"></a>

### Similar submissions

The original discusses changing account details, bundle identifiers, code names and image hashes. The reviewer assessed the feature set. Cosmetic changes, different content or another language did not establish a distinct product.

<details>
<summary>Read the archived message</summary>

> **Guideline 4.3 - Design**
>
> We noticed that your app provides the same feature set as other apps submitted to the App Store; it simply varies in content or language, which is considered a form of spam.

</details>

---

<a id="enforcement"></a>

## Account enforcement

[简体中文](README.zh-CN.md#enforcement) · [Back to contents](#guide-index)

<a id="case-709"></a>

### Investigation notice

The author suspected ranking manipulation or a purchased developer account. The message listed possible forms of misleading conduct without confirming the author’s theory.

<details>
<summary>Read the archived message</summary>

> We are unable to continue this app's review because your Apple Developer Program account is currently under investigation for not following the App Store Review Guidelines' Developer Code of Conduct.
>
> Inaccurately describing an app or service
>
> • Misleading app content
>
> • Engaging in inauthentic ratings and reviews manipulation
>
> • Providing misleading customer support responses
>
> • providing misleading responses in Resolution Center
>
> • Engaging in misleading purchasing or bait-and-switch schemes

</details>

<a id="case-1098"></a>

### Removal risks

The author reported removals and possible account termination involving pornography, gambling or illegal drugs.

<a id="case-1100"></a>

### Account termination

Other reported risks included chart manipulation, fake reviews, copyright disputes, fraud and misuse of enterprise distribution.

<a id="case-1102"></a>

### Responding to warnings

The author recommended a calm appeal with supporting evidence and warned against transferring a disputed app while the issue was open.

<a id="case-1104"></a>

### Linked organizations

The author worried that shared memberships across developer organizations could expose multiple accounts to enforcement. The notes provide no evidence of how Apple associates accounts.
