The resumes config file details the resumes that users can download from the website. They will be displayed on your home page for the users to download.

# Properties
The resumes config file contains a list of resumes, each with two properties: A title and a file link. You can also define whether the resumes have contact information or not (false by default). **You can also leave this file empty and if left empty, the resume section will not be displayed on your website.**

## hasContactInfo
* **Type**: Boolean
* **Default Value**: false
* **Description**: Set to true if you include contact information on your resumes, otherwise set it to false.

## resumes
* **Type**: List of Resume objects.
* **Default Value**: Empty
* **Description**: The list of resume objects to use for the home page. See the below outline of the Resume object.

# Resume Object
The Resume object is used to describe the basic properties of a resume that a user can download.

## Properties
### file
* **Type**: URL
* **Default Value**: Empty
* **Description**: The URL to the resume file. Can be stored locally or remotely.
### title
* **Type**: String
* **Default Value**: Empty
* **Description**: The text to display for the download link. Should be the description of what job title the resume is for.

# Example Configuration
```json
{
    "hasContactInfo": true,
    "resumes": [
        {
            "file": "resumes/vr-swe.pdf",
            "title": "Virtual Reality Software Engineer"
        },
        {
            "file": "resumes/mr-swe.pdf",
            "title": "Mixed Reality Software Engineer"
        },
        {
            "file": "resumes/ai-swe.pdf",
            "title": "Artificial Intelligence Software Engineer"
        }
    ]
}
```