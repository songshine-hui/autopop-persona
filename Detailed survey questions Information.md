# Detailed survey questions Information
This appendix provides detailed information about the survey questions used for evaluation in the PSID and SHED datasets. For each dataset, we report the set of survey questions used in the questionnaire response simulation task, together with their corresponding original dataset variables and answer spaces. For both datasets, ground-truth answers are derived directly from the original survey records via deterministic encoding rules. All questions listed in this section are treated as prediction targets during evaluation and are strictly excluded from persona construction, feature selection, and model inputs. No external data are used, ensuring a fully leakage-free evaluation protocol.

## PSID Survey Questions

PSID survey questions used in the evaluation task and their corresponding dataset fields.

| QID | PSID Variable | Survey Question | Answer Space |
| --- | --- | --- | --- |
| q1 | ER84043 | In the past year, did you both invest money in a farm or business and sell a farm or business? | Yes / No / Unknown |
| q2 | ER82885 | In the last 12 months, did you or other adults in your household ever cut the size of your meals or skip meals because there wasn't enough money for food? | Yes / No / Unknown |
| q3 | ER82887 | In the last 12 months, did you ever eat less than you felt you should because there wasn't enough money for food? | Yes / No / Unknown |
| q4 | ER82890 | In the last 12 months, did you or other adults in your household ever not eat for a whole day because there wasn't enough money for food? | Yes / No / Unknown |
| q5 | ER84048 | Since January 2021, did you or anyone in your family buy or sell any shares of stock in publicly held corporations, stock mutual funds, or investment trusts? | Buy / Sell / Both / Neither / Unknown |
| q6 | ER82442 | Have you been looking for another job or work during the past four weeks? | Yes / No / Unknown |
| q7 | ER82069 | Have you worked with your bank or lender to restructure or modify your first mortgage or loan because of missed payments? | Yes / No / Unknown |
| q8 | ER82160 | Did you work any overtime which isn't included in that? | Yes / No / Unknown |
| q9 | ER82692 | Did you miss any work due to a vacation or time off? | Yes / No / Unknown |
| q10 | ER82070 | How likely is it that you will continue to be behind, or will fall behind, on your first mortgage or loan payments in the next 12 months? | High / Medium / Low / Unknown |
| q11 | ER84034 | Since January 2021, have you made additions or improvements totaling $10,000 or more to any homes or other real estate that you own? | Yes / No / Unknown |
| q12 | ER84150 | In addition to any pension or retirement plan, do you have any tax-deferred compensation or savings plans through your current job? | Yes / No / Unknown |
| q13 | ER85222 | Not counting the donations you already mentioned, did you make any donations during 2022 to organizations that help people in need of food, shelter, or other basic necessities? | Yes / No / Unknown |
| q14 | ER84524 | Have you had a vaccine for COVID-19? | Yes / No / Unknown |
| q15 | ER85208 | Did you make any donations specifically for religious purposes or spiritual development? | Yes / No / Unknown |
| q16 | ER82958 | For your second vehicle, did you buy it, lease it, receive it as a gift, or obtain it in some other way? | Buy / Lease / Gift / Other / Unknown |
| q17 | ER83872 | In 2022, did you or anyone in your family provide financial support to anyone not living with you, such as child support or money given to parents? | Yes / No / Unknown |
| q18 | ER82148 | Would you say you definitely will move, probably will move, or are you more uncertain? | Definite / Probable / Uncertain / Unknown |
| q19 | ER84024 | Since January 2021, did you buy or sell any real estate other than your main home, such as a vacation home or rental property? | Buy / Sell / Both / Neither / Unknown |
| q20 | ER85243 | Not counting the donations you already mentioned, did you make any donations during 2022 toward educational purposes? | Yes / No / Unknown |


## SHED Survey Questions

SHED survey questions used in the evaluation task and their corresponding dataset fields.

| QID | SHED Variable | Survey Question | Answer Space |
| --- | --- | --- | --- |
| q1 | EF1 | Have you set aside emergency or rainy day funds that would cover your expenses for 3 months in case of sickness, job loss, or other emergencies? | Yes / No / Unknown |
| q2 | pay_casheqv | Would you handle a $400 emergency expense with cash or its equivalent? | Yes / No / Unknown |
| q3 | K5A_b | In the past 12 months, have you cashed out money from your retirement accounts? | Yes / No / Unknown |
| q4 | EF5C | Other than any credit card bills you may have, did you pay all your bills in full last month? | Yes / No / Unknown |
| q5 | K5A_c | In the past 12 months, have you reduced your regular contributions to your retirement accounts? | Yes / No / Unknown |
| q6 | S16_a | In the past year, have you bought cryptocurrency or held it as an investment? | Yes / No / Unknown |
| q7 | EF3_a | If you had a $400 emergency expense, would you put it on your credit card and pay it off in full at the next statement? | Yes / No / Unknown |
| q8 | DC4 | How comfortable are you with choosing and managing your investments? | Very / Mostly / Slightly / Not / Unknown |
| q9 | INF3_f | Did you work more or get another job because of increases in prices over the past 12 months? | Yes / No / Unknown |
| q10 | A0B | Was there a time in the past 12 months that you desired credit but chose not to submit a credit application? | Yes / No / Unknown |
| q11 | BNPL1 | In the past year, have you used a "Buy Now Pay Later" service to buy something? | Yes / No / Unknown |
| q12 | C3P | Last month, how did you handle your credit card bills? | None / Minimum / Missed / Unknown |
| q13 | D44_d | In the past 12 months, have you started a new job? | Yes / No / Unknown |
| q14 | D44_a | In the past 12 months, have you asked for a raise or a promotion? | Yes / No / Unknown |
| q15 | D44_e | In the past 12 months, have you voluntarily left a job? | Yes / No / Unknown |
| q16 | ND4_c | In the past year, have you purchased additional insurance because of natural disasters or severe weather events? | Yes / No / Unknown |
| q17 | K0 | Do you think that your retirement savings plan is currently on track? | Don't know / No / Yes / Unknown |
| q18 | R1_c | Is renting being more convenient or flexible a reason why you rent your home rather than own? | Yes / No / Unknown |
| q19 | E1_a | During the past 12 months, was there a time when you needed prescription medicine but went without because you couldn't afford it? | Yes / No / Unknown |
| q20 | E1_c | During the past 12 months, was there a time when you needed mental health care or counseling but went without because you couldn't afford it? | Yes / No / Unknown |