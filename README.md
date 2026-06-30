[Instagram Profile Followee Scraper](https://apify.com/globalapi/instagram-profile-followee-scraper?fpr=data)

Fast and reliable Instagram data scraper that extracts user profiles, followers, and followings.

## What It Does

This scraper collects Instagram data including:

- **User Profiles**: Get detailed profile information including bio, follower count, following count, post count, and profile pictures
- **Followers List**: Extract complete followers list from any public or verified account
- **Following List**: Extract complete following list from any public or verified account

## Features

✅ **Works with Verified Accounts** - Scrape data from verified profiles and influencers

✅ **Fast Extraction** - High-speed data collection with efficient pagination

✅ **No Rate Limits** - Optimized to handle large-scale scraping

✅ **Public Accounts Only** - Works with all publicly accessible Instagram profiles

✅ **Bulk Processing** - Scrape multiple users at once

✅ **Profile Enrichment** - Optional detailed profile data for each follower/following

## Input

```
{
  "type": "followers",
  "username": ["cristiano", "leomessi"],
  "maxItem": 100,
  "additionalDetails": false
}
```

### Parameters

- `type` (required): Choose from `followers`, or `followings`
- `username` (required): Array of Instagram usernames to scrape
- `maxItem` (optional): Maximum number of items to collect (default: unlimited)
- `additionalDetails` (optional): Get full profile data for each follower/following (default: false)
- `resumeCursor` (optional): Resume from a previous run using pagination cursor

## Output

Data is saved to the dataset in JSON format with complete user information including:

- Username and full name
- Profile picture URLs
- Follower/following counts
- Bio and external URLs
- Verification status
- Privacy status
- And more...

## Use Cases

- Influencer analysis
- Audience research
- Competitor analysis
- Marketing insights
- Social media monitoring

## Speed

Optimized for high-speed extraction with smart pagination and efficient data handling. Can process thousands of followers/followings quickly.