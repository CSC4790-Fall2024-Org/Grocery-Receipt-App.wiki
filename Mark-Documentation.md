## 1. Feasibility:
The baseline resources needed for this app already exist, the challenge is combining them into a streamlined app. The OCR we are planning to use for text reading is Amazon Extract (https://aws.amazon.com/textract/). It is free for 100 pages per month, so beyond our testing phase we will need to either switch accounts to one of the other group members or consider paying for the API. For under a million pages in a month, it would be $65 which is not cost effective for our purposes, so avoiding this situation is for the best.

The uploaded photo and produced data will all be temporarily stored, so now database or authentication will be needed.

There is a potential for sending messages to the people you are sharing the receipt with, however that is a feature we will only add if we have time. That will use sms libraries already implemented in ReactNative.
