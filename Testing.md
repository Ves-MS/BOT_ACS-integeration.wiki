### Step 1: Test your BOT using Web Chat

1. Go back to your BOT resource

1. In the left pane, Select **Test in Web Chat**

![14](https://user-images.githubusercontent.com/66280211/211088817-2d9331d5-27a3-405c-8038-06b958490abd.png)

**NOTE: This test will just prove that your BOT is configured properly**


### Step 2: Test ACS integration with the BOT using Composite application

1. Go back to your ACS resource

![15](https://user-images.githubusercontent.com/66280211/211089535-dd753a2b-173f-4027-89cc-ac8261eb0cb5.png)

2. Make a note of the **ACS endpoint ID** form the **Overview **pane

![20](https://user-images.githubusercontent.com/66280211/211091375-53ea76e5-7315-4905-88ac-f8e19c95bef2.png)


3. Select **Identities & User Access Tokens** from the left pane and configure a Chat identity and token. Make a note of them which we will be using it for testing in coming steps

![16](https://user-images.githubusercontent.com/66280211/211089727-487f1985-6007-409b-bcd3-e1716d5ff8c3.png)

4. Open your **Bot resource** and Select **Channel **tab from the left pane and make sure the channel status is **Healthy**

![17](https://user-images.githubusercontent.com/66280211/211090022-d8877bbf-acef-4d1f-89bc-fbf8c7348710.png)

5. Make a note of the Bot ACS ID 

![18](https://user-images.githubusercontent.com/66280211/211090325-0ac98328-a92e-4273-a1cd-ddc5ed2bab7e.png)

6. By now you will be having the below data

* Identity from ACS resource ID blade
* User access token from ACS resource ID blade
* BOT ACS ID from Bot resource channel blade
* ACS Endpoint ID

7. To test the BOT-ACS integration follow the below steps.

* Navigate to the **Chat Composite App** by accessing the link [here](https://azure.github.io/communication-ui-library/?path=/story/composites-chat-basicexample--basic-example)

![19](https://user-images.githubusercontent.com/66280211/211091449-317f6acc-d297-4426-881c-bd45d4c1d725.png)

* Fill in the data obtained from the previous steps in the Chat Composite app. 

![21](https://user-images.githubusercontent.com/66280211/211092126-fdc9f069-3445-459b-81bd-d2f0a04b7b4f.png)

**_NOTE: User access token is same for both User and the BOT_**

