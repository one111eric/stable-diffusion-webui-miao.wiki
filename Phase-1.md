### Phase 1 intro
Following our discussions and evaluations, we have decided to proceed cautiously and break Phase 1 down into several MVP stories. This approach will make development easier and help us get more familiar with the webui while also preventing unknown bugs.


### MVP 1
* After reviewing several tutorials on YouTube, I noticed how users often interact with the Web UI and what their primary goals and tasks are.
* During this phase, the top priority is to organize all the components in a way that makes them more intuitive and aligned with the main use cases and user stories. This will significantly enhance the usability of the interface. Moving the libraries to the top is a critical improvement that will have a huge impact on the overall usability.
* Firstly, users need to be aware of the existence of “extra networks”. This is the most commonly reported usability issue across various sources and tutorials.
* Secondly, the "extra networks" are not meant to be changed too often, and may even conflict with each other if their training had separate directions. Therefore, this decision-making process should be considered a higher-level decision that users need to think through. It is as important as the text prompt.
* Thirdly, there is a high likelihood that the panel becomes too long when users install many models. Placing it in the middle of the page can be distracting for users when they want to scroll back to the text prompt.
* Moreover, except for the checkpoint, all other networks are operated through the text prompt, which means users have to scroll up and down multiple times for a single adjustment when the "extra network" panel remains in the same position as it is now.
* Furthermore, the name "extra networks" is not ideal because it includes checkpoint models, which are actually required and not extra. This can create confusion.
* Therefore, moving the library to the top will increase user awareness and reduce the frequency and distance of scrolling for making adjustments when creating images. Additionally, placing the "Generate" button closer to the result when the panel is open can be beneficial.
* Renaming it to "model and network library" can make more sense to users who are not familiar with SD yet.


![MVP 1](https://user-images.githubusercontent.com/11896037/223666019-c384d5c4-cdd7-4cd3-b6bc-62357b411466.png)

### MVP 2
* Our objective with MVP 2 is to improve the user experience of the T2I Generation Options.
* While the original UI works, users can find it frustrating to understand what each control is doing due to the lack of organization. We plan to reorganize and layout the UI and components in a way that makes more sense to the users.
* To achieve this, we will break down the options and controls into clear and concise subsections. We will align them with a unified style and provide a clearer label and visual indication for users to understand what each option does.
* This will not only improve the usability of the interface but also increase the potential for feature upgrades in the future.


![MVP 2](https://user-images.githubusercontent.com/11896037/223666568-36b1b0cf-ecde-494e-b229-f1a51aa270d6.png)
