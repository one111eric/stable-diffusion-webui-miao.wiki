Phase 1 intro

* After reviewing several tutorials on YouTube, I noticed how users often interact with the Web UI and what their primary goals and tasks are.
* During this phase, the top priority is to organize all the components in a way that makes them more intuitive and aligned with the main use cases and user stories. This will significantly enhance the usability of the interface. Moving the libraries to the top is a critical improvement that will have a huge impact on the overall usability.
* Firstly, users need to be aware of the existence of “extra networks”. This is the most commonly reported usability issue across various sources and tutorials.
* Secondly, the "extra networks" are not meant to be changed too often, and may even conflict with each other if their training had separate directions. Therefore, this decision-making process should be considered a higher-level decision that users need to think through. It is as important as the text prompt.
* Thirdly, there is a high likelihood that the panel becomes too long when users install many models. Placing it in the middle of the page can be distracting for users when they want to scroll back to the text prompt.
* Moreover, except for the checkpoint, all other networks are operated through the text prompt, which means users have to scroll up and down multiple times for a single adjustment when the "extra network" panel remains in the same position as it is now.
* Furthermore, the name "extra networks" is not ideal because it includes checkpoint models, which are actually required and not extra. This can create confusion.
* Therefore, moving the library to the top will increase user awareness and reduce the frequency and distance of scrolling for making adjustments when creating images. Additionally, placing the "Generate" button closer to the result when the panel is open can be beneficial.
* Renaming it to "model and network library" can make more sense to users who are not familiar with SD yet.