Reference Link: http://basicodingfordummies.blogspot.com/2015/07/fetching-and-analyzing-data-with.html

The endpoints of the Instagram API are very clearly defined and nicely documented (https://instagram.com/developer/?hl=en). Before starting, you can play around with the API console to get a feel of the queries you’ll want to use (https://instagram.com/developer/api-console/?hl=en).

First you have to authenticate and authorize your application. If you have an Instagram account, you can quickly find your User ID and Access Token using this app - http://www.pinceladasdaweb.com.br/instagram/access-token.

Objective: This code fetches the data from Instagram corresponding to a particular tag, parses the JSON response and then further analyzes it.

To run it you’ll need to add the json-simple-1.1.1 jar to your class path. If you’re using Eclipse, here’s how to add the jar to your class path:

1. Download json-simple-1.1.1 jar here – https://code.google.com/p/json-simple/downloads/detail?name=json-simple-1.1.1.jar&can=2&q=
2. Right click on your project
3. Select Build Path
4. Configure Build Path
5. Select the Libraries Tab 
6. Add External Jars

Here’s the complete code and after that, a little bit of explanation (although the comments in the code make it fairly self-explanatory, I hope).

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.net.URL;
import java.util.HashSet;
import java.util.Set;
import java.io.BufferedWriter;
import java.io.FileWriter;
import org.json.simple.JSONArray;
import org.json.simple.JSONObject;
import org.json.simple.parser.JSONParser;
import org.json.simple.parser.ParseException;


/** 
 * Fetches the data from Instagram corresponding to a particular tag
 * Parses the json response and then further analyzes it 
 */ 

public class TagFetch {
 public String base_url = "https://api.instagram.com/v1/tags/";
 public String access_token = "2288218756.5b9e1e6.b0da2d05b21f4e879778a5443b4352ce";
//Remember to add your own access token here
 public String tag = "halloween2015";
 public String suffix_url = "/media/recent?access_token=";

 /** 
  * public constructor to initialize the access-token
  * @param access_token String containing the access-token
  */ 

 public TagFetch(String access_token) {  
  this.access_token = access_token;
 } 

 /** 
  * public constructor to initialize the tag name and the access token
  * @param tag String containing the tag name
  * @param access_token String containing the access-token
  */ 

 public TagFetch(String tag, String access_token) { 
  this.tag = tag;
  this.access_token = access_token;
 }

 /** 
  * public default constructor to initialize the object
  */ 

 public TagFetch() {}

 /** 
  * Given a tag returns the first page of the JSON response
  * @param tag String containing the tag name which is to be searched
  * @return String containing the JSON response
  * @throws IOException
  */ 

 public String getJSONTag(String tag) throws IOException { 
  String url; 
  BufferedReader br;
  String temp = "";
  String response = ""; 

  url = base_url + tag + suffix_url + access_token;
  URL instagram = new URL(url);

  br = new BufferedReader(new InputStreamReader(instagram.openStream()));

  while((temp = br.readLine()) != null) { 
   response = response + temp;
  }

  return response;
 }

 /** 
  * Given a link to the API endpoint returns the JSON response
  * @param link String containing the link of the endpoint
  * @return String containing the response
  * @throws IOException
  */ 

 public String getJSONResponse(String link)throws IOException { 
  URL url = new URL(link);
  String temp = "";
  String response = "";
  BufferedReader br;

  br = new BufferedReader(new InputStreamReader(url.openStream()));

  while((temp = br.readLine()) != null) { 

   response = response + temp;
  }

  return response;
 } 

 /** 
  * Given a JSON string returns the JSONArray containing the data
  * @param response String containing the JSON response
  * @return JSONArray containing the data field of the JSON response
  * @throws ParseException
  */ 

 public JSONArray getParsedDataArray(String response,String array_field_name) throws ParseException { 
  JSONParser parser = new JSONParser();
  JSONObject parsed_object = (JSONObject) parser.parse(response);
  JSONArray data_json = (JSONArray) parsed_object.get(array_field_name);

  return data_json;
 }

 /** 
  * Given a JSON response of the tag endpoint API returns the url to the next page
  * @param response String containing the Json response
  * @return String containing the next URL
  * @throws ParseException
  */ 

 public String getNextURL(String response) throws ParseException { 
  String next_url = "";
  JSONParser parser = new JSONParser(); 
  JSONObject parsed_object = (JSONObject) parser.parse(response);
  JSONObject pagination = (JSONObject) parsed_object.get("pagination");

  next_url = (String) pagination.get("next_url");

  return next_url;
 }

 /** 
  * Returns a Set of tags from a given JSON data array
  * @param data_array JSONArray containing the set of data per response
  * @return Set<String> containing the collection of tags
  */ 

 public Set<String> getTagSet(JSONArray data_array) throws IOException { 
  Set<String> tag_set = new HashSet<String>();
  JSONObject temp;
  JSONArray tag_array;

  for (int i = 0; i < data_array.size(); i++) { 
   temp = (JSONObject) data_array.get(i);
   tag_array = (JSONArray) temp.get("tags");

   for (int j = 0; j < tag_array.size(); j++) {  
    tag_set.add((String) tag_array.get(j));
   }
  }

  return tag_set;
 }

 /** 
  * Returns a Set of caption text from a given JSON data array
  * @param data_array JSONArray containing the set of data per response
  * @return Set<String> containing the collection of caption text
  */ 

 public Set<String> getCaptionTimeText(JSONArray data_array) { 

  JSONObject temp;
  JSONObject caption_object;
  String created_time = "";
  String text = "";
  Set<String> text_set = new HashSet<String>();

  for (int i = 0; i < data_array.size(); i++) { 
   temp = (JSONObject) data_array.get(i);
   caption_object = (JSONObject) temp.get("caption");

   created_time = (String) caption_object.get("created_time");
   text = (String) caption_object.get("text");
   text_set.add(text);
  }

  return text_set;
 }
 
 /** 
  * Returns a Set of Location text from a given JSON data array
  * @param data_array JSONArray containing the set of data per response
  * @return Set<String> containing the collection of caption text
  */ 

 public Set<String> getLocation(JSONArray data_array) { 

  JSONObject temp;
  JSONObject location_object;
  String created_time = "";
  String text = "";
  Set<String> locationName_set = new HashSet<String>();

  for (int i = 0; i < data_array.size(); i++) { 
   temp = (JSONObject) data_array.get(i);
   location_object = (JSONObject) temp.get("location");

   if(location_object != null) {
	   text = (String) location_object.get("name");
	   locationName_set.add(text);
   }
  }

  return locationName_set;
 }

 /** 
  * Prints out the results to a file
  * @param Set<String> arr being the set to be printed, String type defining whether tagset or caption text is being printed
  * @throws IOException
  */ 

 public void commitToFile(Set<String> arr, String type) throws IOException { 
  FileWriter fw;
  BufferedWriter bw;

  fw = new FileWriter("halloween2015.txt", true);
  bw = new BufferedWriter(fw);

  if (type == "t") {
   bw.write("\n\nTAG SET\n\n");
  }
  else if (type == "c") {
   bw.write("\n\nLOCATION TEXT\n\n");
  }

  for (String s : arr) {
   bw.write(s);
   bw.write(" ");
  }

  bw.close();
  fw.close();
 }

 /** 
  * Defines the tag processing pipeline for a given tag name
  * @param tag_name String containing the tag name
  * @throws IOException 
  * @throws ParseException
  */ 

 public void TagPipeline(String tag_name) throws IOException, ParseException { 
  String response = getJSONTag(tag_name);
  String next_url = getNextURL(response);
  int page_count = 1; 

  FileWriter fw = new FileWriter("halloween2015.txt");
  BufferedWriter bw = new BufferedWriter(fw);

  while(!next_url.isEmpty()) { 
   JSONArray data_array = getParsedDataArray(response,"data");

   System.out.println("==================== Tag set ===================\n");
   System.out.println(getTagSet(data_array));
   commitToFile(getTagSet(data_array), "t");

   System.out.println("\n==============================================\n");
   System.out.println("====================== Location Text ==================\n");
   System.out.println(getLocation(data_array));
   commitToFile(getLocation(data_array), "c");

   System.out.println("\n======================================================\n");
   response = getJSONResponse(next_url);
   next_url = getNextURL(response);

   System.out.println("Page Count : " + page_count++);
   System.out.println("Next URL : " + next_url);
   System.out.println();

   if (page_count > 30) { 
    break;
   }
  }

  bw.close();
  fw.close();
 } 

 /** 
  * Main function to test the functionality of the class
  * @param args 
  * @throws IOException
  * @throws ParseException
  */ 

 public static void main(String args[]) throws IOException, ParseException { 
  TagFetch tags = new TagFetch();
  tags.TagPipeline("halloween2015");  
 }
}
```

STEPS:

1. You need an access token to fetch data from Instagram. Additionally, you can search based on a tag, media-id, geo-id etc.
2. I’ll be searching based on a list of recently tagged media. The request is of the form https://api.instagram.com/v1/tags/{tag-name}/media/recent?access_token=ACCESS-TOKEN. The tag I’m searching for is “Zara”.
3. Results are returned as pages of JSON results. In this case I chose to access 30 pages of results although there is no hard limit on the number of pages you can access. 
4. The function getJSONResponse(String) downloads the next page of JSON results.
5. I’ve only collected the tagsets and caption-texts and location associated with a particular tag but you can also collect other sorts of useful information.  
6. Then we simply print the data out to “halloween2015.txt” and out on the console.

If you’re interested in developing your own side projects using the Instagram API, here’s a nice short paper you might want to have a look at - What We Instagram: A First Analysis of Instagram Photo Content and User Types (http://rakaposhi.eas.asu.edu/instagram-icwsm.pdf). 