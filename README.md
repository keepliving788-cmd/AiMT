# ChatCollect - AI Interactive Data Collection Demo

An AI-powered interactive data collection system for sales personnel to submit and collect customer information for CRM entry.

## Features

### Module 1: Field Configuration
- Configure collection fields with custom validation rules
- Support multiple field types:
  - Text Input
  - Multi-line Text
  - Dropdown Select
  - Image Upload
  - File Upload
  - Location
- Set validation rules:
  - Required field
  - Min/Max length
  - Pattern validation (email, phone, numbers, alphanumeric, custom regex)
- AI parsing keywords for intelligent field recognition

### Module 2: AI Data Collection
- **Chat-based Interface**: Natural conversation with AI assistant
- **Text Parsing**: Automatically extracts:
  - Registration Number
  - Owner Name
  - Contact Phone
  - Email Address
  - ID Number
  - Postal Code
  - Street Address
  - Business Industry (from keywords)
  - Registration Type
  - ID Type
- **Image Upload & AI Recognition**:
  - Business License Photo
  - Interior Photo
  - Exterior Photo
  - Automatic OCR simulation for license numbers
- **File Upload & Mapping**:
  - Account Verification Document
  - Automatic file type recognition based on filename
- **Location Selection**:
  - Interactive map simulation
  - Country/Region/City selection
  - Postal code and address input
- **Smart Suggestions**: AI suggests options based on parsed data
- **Real-time Progress**: Shows completion status of required fields
- **Data Review & Edit**: Preview collected data with confidence indicators
- **Submit to CRM**: Final validation and submission

## How to Use

1. Open `chatcollect.html` in any modern web browser
2. **Field Configuration** tab: Review and customize collection fields
3. **Data Collection** tab: Start collecting customer information
   - Type customer information naturally
   - Upload business documents and photos
   - Select location on map
   - Review and edit parsed data
   - Submit when complete

## Supported Input Examples

### Text Input
```
Registration Number: ABC123456
Owner: John Smith
Phone: +1-555-0123
Email: john@example.com
Address: 123 Main Street, Suite 100
```

### Image Recognition Keywords
- `license`, `business`, `registration` → Business License Photo
- `interior`, `inside`, `shop` → Interior Photo
- `exterior`, `outside`, `store` → Exterior Photo

### File Recognition Keywords
- `verification`, `account`, `bank` → Account Verification Document

## Technology

- Pure HTML5, CSS3, and JavaScript
- No external dependencies
- Works offline
- Responsive design for desktop and mobile

## Demo Purpose

This is a prototype demonstration for:
- Sales team CRM data entry workflows
- AI-assisted form filling
- Multi-modal data collection (text, image, file, location)
- Smart field parsing and validation
