# Welcome to the Social-Buzz-Data-Analysis-And-Insights wiki!
1.**Data Dictionary of our data**

     ![image](https://user-images.githubusercontent.com/31557847/200135594-0ba09a20-3917-4b30-8938-66cfb48813d6.png)
     ![image](https://user-images.githubusercontent.com/31557847/200135604-22232693-8220-4633-8d39-57c9aeb35421.png)

2. **Our data model**
    ![image](https://user-images.githubusercontent.com/31557847/200135572-3ea36d9e-7d72-4b7c-a8b4-91fa0b55243b.png)

3. Our goal

4. Data Cleaning and Transformations
   We are only focusing on answer our business question - which is to to figure out the top 5 categories with the largest popularity.
   So we are only focusing on Content, Reaction Types and Reactions Datasets
   a. Removing unnecessary rows to answer our questions like URL, User ID
   b. Changing name of Type to Category Type 
   c. In Content Category Field in Content Dataset, we saw some mismatches like
      duplicate Content Categories like "animals",animals
      We replaced " with nothing in excel so to eliminate above problem
   d. Removed rows with blank Type in Reactions Dataset in Excel
      Before
      ![Screenshot (12)](https://user-images.githubusercontent.com/31557847/200136139-ed70c731-9f9c-44b9-945f-353d0e8c43b0.png)
      After
  
     ![Screenshot (13)](https://user-images.githubusercontent.com/31557847/200136172-ff0655b8-743c-493e-b5a7-1be324bef899.png)

5. Combining 3 different datasets into single dataset (e Reaction table as your base table, then first join the relevant columns from your Content data 
  set, and then the Reaction Types data set.)
   Using Vlookup to get Sentiment , Score from ReactionTypes Table using common field Type
   
   ![Screenshot (14)](https://user-images.githubusercontent.com/31557847/200136710-8cbcf0ad-5565-40b7-b436-6481d4b6d16c.png)
   ![Screenshot (15)](https://user-images.githubusercontent.com/31557847/200136762-ab6f561b-7e83-4f02-ad24-214b4babc763.png)
  
   Using Vlookup to get Category from Category Dataset using ContentId as common field and finding the exact match
   
   ![Screenshot (16)](https://user-images.githubusercontent.com/31557847/200136791-18b323cf-3247-43a3-99c3-2e25a684c54e.png)

6. Final Combined dataset 
   
   ![image](https://user-images.githubusercontent.com/31557847/200136839-74c2eb70-dfa1-4ebe-8e92-c68177655031.png)

7. We can either create a pivot table with categories and sum of scores to get top 5 categories that are trending
   
  ![image](https://user-images.githubusercontent.com/31557847/200137556-0be9b4ca-d260-409f-bfe3-213e0b810c07.png)
  OR

8. We can first find distinct categories removing duplicate categories and using SUMIF formulae to get sum of scores for all categories,
  sort them by descending sum of scores to get top 5 trending categories
  
  ![image](https://user-images.githubusercontent.com/31557847/200137879-80baf180-9cd2-4202-9e60-4da383098d54.png)
  
  ![image](https://user-images.githubusercontent.com/31557847/200137969-cfb015f2-89af-4e0f-a134-a01e4f81d5e4.png)


  




   


   

   

   
   



      






