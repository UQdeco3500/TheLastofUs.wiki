# 1.0 Design Process

## 1.1 Problem Statement
In today's digital age, shoppers want a shopping experience that understands their unique style and needs. They want to see and pick outfits that fit their personal style and the occasion. But with so many fashion choices, it's hard for them to imagine and decide what looks best. Also, they want their choices to work both online and in the store. Plus, they want to make eco-friendly choices. 

_How might we simplify and enhance the shopping experience to help users confidently make personalized and sustainable fashion decisions?_


## 1.2 Design Requirements
According to our contextual inquiry, we have discovered six crucial groups of design requirements that must be met to ensure a successful outcome.
* **User Interface and Interaction:** The Smart Mirror should be equipped with a touch-screen display that efficiently showcases various menus and options, making user interaction smooth and intuitive. The mirror's interface should be complemented with a voice assistant that can promptly respond to user commands. A sophisticated gesture recognition system should be in place, detecting and interpreting the user's hand movements for quick actions. For consistency and seamless integration, the mobile app design should echo the aesthetics and functionalities of the smart mirror's interface, ensuring users feel a continuation of their experience when transitioning between devices.

* **Personalization and Recommendation:** At its core, the mirror should utilize advanced AI algorithms and cameras to recognize users' facial features and body shapes. By scanning a QR code or connecting via the mobile app, the mirror should access users' shopping history, preferences, and even their social media profiles. This vast pool of information will allow the mirror to present personalised clothing recommendations tailored to style, occasion, season, and budget. The mobile app should allow users to continually update their preferences, ensuring the mirror's suggestions remain relevant and in-tune with the user's evolving taste.

* **Virtual Try-On and Fitting:** One of the standout features of the Smart Mirror will be its virtual try-on capability, realised through cutting-edge augmented reality (AR) technology. Clothes should be accurately superimposed on the user, with AI algorithms adjusting for fit and size based on user measurements. Users should be able to view their outfits from various angles, possibly using a 3D model or video. Furthermore, the AR should simulate different lighting conditions and backgrounds, giving users a comprehensive view of how an outfit might look in different settings. This virtual wardrobe can also be accessed and organised within the mobile app, ensuring users can revisit and plan outfits anytime, anywhere.

* **Social Media and Sharing:** Social connectivity is paramount. Users should be able to effortlessly share their virtual try-ons or outfits with friends and followers through the app. Additionally, the system should present users with reviews, ratings, and comments from other customers, providing valuable peer insights into products. Moreover, connecting with online influencers or stylists for additional advice can elevate the shopping experience, adding another layer of personal touch. With the mobile app's sharing capabilities, users can directly and conveniently post to their social media platforms, further integrating the shopping experience into their digital lives.

* **Inventory and Transaction:** Integrating real-time inventory management is crucial. By connecting with the store's inventory system, the mirror should immediately display product availability and pricing, possibly through RFID tags or barcodes. Transactions are made effortless with options to finalise purchases directly on the mobile app, which should feature a secure payment gateway and facilitate returns. Users can receive notifications on sales, stock availability, and new arrivals, ensuring they remain updated. Furthermore, the system's ability to collect and analyse user behaviour and feedback will be instrumental in continually refining the experience, ensuring it remains customer-centric.

* **Mobile App Exclusive Features:** The companion mobile app should not only replicate the mirror's functionalities but also introduce exclusive features. Push notifications can keep users updated, while digital lookbooks allow for curated outfit planning. A store locator can guide users to the nearest physical outlets, and periodic style quizzes can ensure the system's understanding of user preferences remains current. Direct feedback mechanisms within the app will be vital in gathering user insights, ensuring the system evolves based on genuine user needs.

Our project aims to create a functional prototype that will address certain design requirements, although not all of them, due to limitations such as time, budget, and technical expertise. The specific features that will be included in the prototype will be discussed in the Minimum Viable Product section of the document.

## 1.3 Changes We Made to Plan
In the initial stages of the "Smart Mirror Project," our target demographic was university students. The vision was to design a smart mirror for home use, primarily to be integrated with students' wardrobes. The central idea revolved around outfit recommendations, a blend of current fashion trends and the actual clothing items students possessed in their wardrobes.
However, as the project progressed, several challenges and insights emerged that influenced our direction. Our user research and the invaluable feedback from our tutor unveiled some significant obstacles with the home integration approach. One of the primary challenges was the practicality of syncing the mirror with real-time wardrobe contents. Factors like laundry cycles meant that the mirror might not always display the most accurate or helpful outfit options. Moreover, from a financial standpoint, potential users expressed concerns about the mirror being a costly investment for individual use.

An enlightening perspective emerged from some users who envisioned the smart mirror's potential in a retail environment. They highlighted the convenience of such a mirror in fashion stores, enabling a virtual try-on experience. This would eliminate the often cumbersome process of physically searching for clothes, and repeatedly going to and from fitting rooms.

Given these insights and the consistent feedback, we made a strategic pivot. We decided to refocus our design approach, tailoring the smart mirror for fashion retail environments. This iteration of the Smart Mirror would not only allow shoppers to virtually try on and explore clothing options but also integrate a community feature. This would keep users informed about trending outfits and spotlight popular choices within the community, adding another layer of interactivity and user engagement to the shopping experience.

Therefore, while our initial vision evolved, these changes were rooted in research, feedback, and the aim to maximise the mirror's potential and user satisfaction.

## 1.4 How Our System Works
We centred our efforts towards developing the app that complements the smart mirror. In accordance with the specifications we devised, we also established a prioritization matrix for our prototype as illustrated below.

<img alt="PresentationSlide1" src="https://github.com/UQdeco3500/TheLastofUs/blob/master/Application/lib/assets/GithubWikiPics/Design%20Process%20Wiki%20Image%201%20and%20Stand%20Up%202%20Wiki%20Image%202.jpeg">

Based on the predefined details of our prototype, we created a diagram of the application's architecture.

<img alt="PresentationSlide1" src="https://github.com/UQdeco3500/TheLastofUs/blob/master/Application/lib/assets/GithubWikiPics/Design%20Process%20Wiki%20Image%202.jpeg">

The Smart Mirror Companion App aims to augment the shopping experience by providing users with personalised fashion recommendations and the ability to virtually try-on outfits. The application's structure has been segmented into four primary categories: Initial Setup, Brand Page, Community, and Profile.
### **1. Initial Setup:**
Upon first use, users will be guided through a setup process to optimize their experience.
Appearance Setup: Users can set up their appearance by either scanning themselves at the mirror or using the companion app.
Preference Setup: The app offers customization options for outfit preferences, accessories preferences, and personal style. This will assist the AI in curating suggestions tailored to the user's unique tastes.

### **2. Brand Page**
The Brand Page is the core of the shopping experience.
* _**Brand Integration:**_ Users can add different brands, expanding the range of fashion products available for virtual try-on.
* _**Apparel Exploration:**_ Users can view various apparels from integrated brands, explore new collections, and receive personalized suggestions ("For You") and community suggestions.

* Virtual Try-On: The highlight feature allows users to virtually try on apparel. This can be visualized directly on the app, on the smart mirror, or even within trial rooms.

### **3. Community**
A social dimension that allows users to explore and connect with a broader community of fashion enthusiasts.
* _**Brand Exploration:**_ Users can view different brands popular within the community.

* _**Trending & Popular:**_ Users can discover trending styles, the most liked outfits, and what's popular in their vicinity ("Near You").

* _**Recommendations:**_ Based on set preferences, users will receive outfit suggestions. 

* _**Virtual Try-On Community Suggested Outfit:**_ They can also virtually try-on outfits curated by the community

* _**Upload Your Own Styles:**_ upload their own styles for feedback and suggestions.

### 4. Profile:
A personalized space where users can modify their details and settings.
* _**Appearance and Preferences:**_ Users can update their appearance scans, outfit preferences, and accessories preferences.

* _**AI Settings:**_ A standout feature is the AI's adjustability, allowing users to set its influence level - from no AI influence to full AI suggestions.

* _**Other Settings:**_ Additional configurations and settings to fine-tune the user experience.

The Smart Mirror Companion App's design and structure are centred on a personalized and interactive shopping experience. From the initial setup to the deep integration with brands and communities, the app serves as a futuristic bridge between users and their fashion choices. With the added layer of AI, users are ensured a unique blend of personal style and current trends. In essence, it's not just about mirroring what's in front, but also mirroring the user's fashion aspirations.

## 1.5  Main Features Details
The Smart Mirror Companion App's core lies in its Brand Page and Community features. The Brand Page offers a personalised shopping experience, directly connecting users to their favourite fashion brands. Meanwhile, the Community bridges individual tastes with global trends, fostering a space of shared inspiration and style discovery. Together, these features redefine the modern shopping journey.

### 1. **Brand Page:**
The Brand Page acts as a nexus between users and the world of fashion brands, ensuring a seamless integration of personal preferences with the vast offerings of the fashion industry.
* **Brand Integration:** This feature allows users to customize their browsing experience by adding their favorite brands. By expanding the range of fashion products, users have a broader palette to select from, ensuring they're always in touch with brands that resonate with their style.
* **Apparel Exploration:**
       * View Apparels on Brand Page: Users are presented with a visual feast of apparels from their chosen brands, complete with high-resolution images and detailed product information.
      * New Collections: Stay updated with the latest in fashion. This section showcases new arrivals, ensuring users are always ahead of the fashion curve.
      * For You: A curated space based on users' preferences, this section offers personalized clothing suggestions, ensuring the offerings resonate with individual tastes.
      * Community Suggestions: Here, popular community picks are highlighted, allowing users to see what's trending among their peers and perhaps discover something new and stylish.

* **Virtual Try-On:** A revolutionary feature that blends technology with fashion.
     * View on App: Before making a purchase decision, users can virtually wear the apparel on their digital avatar, providing a futuristic dressing room experience.
     * View on Mirror: Elevate the experience by using the smart mirror, which gives users a life-sized virtual try-on, offering a more realistic preview.
### 2. Community:
The Community section is the heart of the social shopping experience, blending individual preferences with collective fashion consciousness.
* **Brand Exploration:**
View Community for Different Brands: See what brands the community is gravitating towards. This offers insights into emerging brand preferences and popular choices.
* **Fashion Discovery:**
       1. Exploring Community: Delve into a dynamic space where users share their styles, looks, and fashion statements.
       2. Near You: Discover fashion trends in one's vicinity. Perfect for understanding local fashion vibes and connecting with nearby fashion enthusiasts.
       3. Trending: A real-time update on what's hot in the community. This section showcases styles that are currently in vogue.
       4. Most Liked: See the top-rated looks and styles. These are community-approved trends that have garnered the most admiration.
* **Interactive Fashion:**
Suggested for You: Based on the user's profile, preferences, and community trends, this section provides personalized fashion recommendations.
Virtual Try-On of Community Curated Outfits: Experience outfits curated by the community on your digital avatar, merging community insights with personal style.
Upload Your Own Styles: A platform for users to showcase their fashion sense, receive feedback, and inspire others. It's about celebrating individuality while being part of a larger fashion-forward community.

## 1.6 Value Added to The Users
The Smart Mirror Companion App encapsulates the essence of modern shopping by offering users these top three values:
* **Tailored Shopping:** Personalized recommendations streamline the shopping experience, ensuring users find what they love faster and with ease.
* **Hassle-Free Try-Ons:** With the virtual try-on feature, users can instantly visualize how outfits fit and appear, drastically reducing the guesswork and time spent in dressing rooms.
* **Community Insights:** Drawing from a rich community of fashion enthusiasts, users gain invaluable insights into trending outfits, ensuring they're always in vogue and making informed fashion choices.

## 1.7 Scenarios and Storyboards

<img alt="PresentationSlide1" src="https://github.com/UQdeco3500/TheLastofUs/blob/master/Application/lib/assets/GithubWikiPics/Design%20Process%20Wiki%20Image%203%20and%20Stand%20Up%202%20Wiki%201.jpeg">

Figure: Storyboard

**Scenario:**

_“Jonathan, an aspiring politician, went into a store one evening, thinking of the big election ahead. He believed a good outfit could give him more confidence. Inside, he found an unusual AI mirror._

_He stepped closer, and the mirror scanned him. Quickly, it showed him some outfits, chosen just for him. There were also other outfit ideas on the side of the mirror. These were called 'Community Choices', things other people bought before._
_A certain blue suit and tie combination looked really good to him. He thought it would be great for his election speeches. With this new technology and the suit, he felt he might have a better chance in the election._

_After Jonathan had admired the blue suit, a subtle notification popped up on the bottom corner of the AI mirror. "Enhance your experience with the Smart Mirror Companion App," it read, with a QR code alongside._

_Curious, Jonathan scanned the code with his phone, leading him to download the app. Within moments, he was presented with an extended virtual wardrobe. The app offered even more personalized fashion recommendations, drawing from the store's broader collection and factoring in his previous selections._

_He also discovered a feature showcasing community reviews, providing insights on the fit, feel, and appearance of various outfits. With several outfit choices saved in the app for different campaign events, Jonathan felt a renewed sense of confidence for the election journey that lay ahead.”_



