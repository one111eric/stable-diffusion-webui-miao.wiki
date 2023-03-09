# Intro & Goal
Following our discussions and evaluations, we have decided to proceed cautiously and break Phase 1 down into several MVP stories. This approach will make development easier and help us get more familiar with the webui while also preventing unknown bugs.


# MVP 1
* After reviewing several tutorials on YouTube, I noticed how users often interact with the Web UI and what their primary goals and tasks are.
* During this phase, the top priority is to organize all the components in a way that makes them more intuitive and aligned with the main use cases and user stories. This will significantly enhance the usability of the interface. Moving the libraries to the top is a critical improvement that will have a huge impact on the overall usability.
* Firstly, users need to be aware of the existence of “extra networks”. This is the most commonly reported usability issue across various sources and tutorials.
* Secondly, the "extra networks" are not meant to be changed too often, and may even conflict with each other if their training had separate directions. Therefore, this decision-making process should be considered a higher-level decision that users need to think through. It is as important as the text prompt.
* Thirdly, there is a high likelihood that the panel becomes too long when users install many models. Placing it in the middle of the page can be distracting for users when they want to scroll back to the text prompt.
* Moreover, except for the checkpoint, all other networks are operated through the text prompt, which means users have to scroll up and down multiple times for a single adjustment when the "extra network" panel remains in the same position as it is now.
* Furthermore, the name "extra networks" is not ideal because it includes checkpoint models, which are actually required and not extra. This can create confusion.
* Therefore, moving the library to the top will increase user awareness and reduce the frequency and distance of scrolling for making adjustments when creating images. Additionally, placing the "Generate" button closer to the result when the panel is open can be beneficial.
* Renaming it to "model and network library" can make more sense to users who are not familiar with SD yet.

![MVP 01](https://user-images.githubusercontent.com/11896037/224040465-d4fd0cdb-b715-4e49-9418-edb9da8ed561.png)

## MVP 1.1
* After we learned the original project structure we decided to make some tweaks based on MVP1. To maximize impact and prevent potential unknown risks at the lowest cost.
* Since the Library (extra networks) button is hardcoded into the "first-raw", we cannot simply swap its position without having to rewrite the entire thing. After a re-evaluation, we have decided to keep it in the first-raw for MVP1 and instead attempt to integrate the "extra-network" tabs into the same row..

![MVP 02](https://user-images.githubusercontent.com/11896037/224040888-910c5e64-9967-440c-8923-6461d5815b25.png)

## MVP 1.2
*We have come to the realization that it is not possible to integrate the model library (extra network tabs) into the first-raw without having to rewrite the entire thing. As a result, we have made further adjustments to MVP1

![MVP 03](https://user-images.githubusercontent.com/11896037/224041229-d99fba1c-77da-43f3-a8a1-5696868ab18a.png)


# MVP 2
* Our objective with MVP 2 is to improve the user experience of the T2I Generation Options.
* While the original UI works, users can find it frustrating to understand what each control is doing due to the lack of organization. We plan to reorganize and layout the UI and components in a way that makes more sense to the users.
* To achieve this, we will break down the options and controls into clear and concise subsections. We will align them with a unified style and provide a clearer label and visual indication for users to understand what each option does.
* This will not only improve the usability of the interface but also increase the potential for feature upgrades in the future.

![MVP 04](https://user-images.githubusercontent.com/11896037/224041810-644bc486-bba3-4dbf-95c4-aee599866e17.png)

# MVP 3  
* In MVP3 we are planning to add a new feature that enhances the usability of the library and solves the problem that users are frustrated with adding notes for each model installed in the library.
* Reorder tabs - Based on research from civitai.com, the checkpoint model remains the most popular, followed by Lora. Additionally, the checkpoint model is required to be loaded first in order to start generating. As such, it should be placed at the forefront of all other models.
* Adding a textbox for users to take notes on each model would be extremely helpful. This feature would allow users to record important information about their own trained models, different versions of the same model, models with specific keywords, or based on certain versions.
* To improve user experience and reduce scrolling, the Generate button should be moved to the Create Gallery section. This will benefit users who frequently navigate to the gallery after pressing the button and do not change prompts often.

![MVP 05](https://user-images.githubusercontent.com/11896037/224042045-9e594ddb-add8-4978-a5d2-1234c4a73cf3.png)

# MVP 4
* Adding a different view to the library in order to save space.
* Under discussion and still working on it

![MVP 06](https://user-images.githubusercontent.com/11896037/224042166-a7795501-0533-4053-8679-75aec00fb7e1.png)

