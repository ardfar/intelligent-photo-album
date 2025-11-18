# Intelligent Photo Album

An AI-powered photo management system that automatically organizes and indexes your photos using advanced computer vision and natural language processing techniques.

## Features

- **Object Detection**: Automatically detects and tags objects in photos using YOLO (You Only Look Once) model
- **Scene Classification**: Classifies photos into categories like architecture, landscape, portrait, food, etc.
- **OCR (Optical Character Recognition)**: Extracts text from images for better searchability
- **Caption Generation**: Generates descriptive captions for images using BLIP (Bootstrapping Language-Image Pre-training)
- **Smart Search**: Search photos by objects, scenes, text content, or natural language queries
- **Album Organization**: Automatically groups photos by detected objects, scene types, and folders
- **Hashtag Generation**: Automatically generates relevant hashtags for social media sharing
- **Web Interface**: User-friendly Flask-based web interface for browsing and managing your photo collection

## Technology Stack

- **Backend**: Python, Flask
- **AI/ML Models**:
  - YOLO (Ultralytics) for object detection
  - Custom PyTorch model for scene classification
  - BLIP (Salesforce) for image captioning
  - EasyOCR for text recognition
  - spaCy for natural language entity extraction
- **Database**: SQLite for photo indexing
- **Frontend**: HTML templates with Flask rendering

## Prerequisites

- Python 3.8 or higher
- CUDA-compatible GPU (recommended for faster inference)
- Sufficient disk space for AI models (~70MB+)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/ardfar/intelligent-photo-album.git
cd intelligent-photo-album
```

2. Install required dependencies:
```bash
pip install flask
pip install ultralytics
pip install easyocr
pip install torch torchvision
pip install transformers
pip install Pillow
pip install spacy
pip install tqdm
pip install requests
```

3. Download the spaCy English model:
```bash
python -m spacy download en_core_web_sm
```

4. Ensure the pre-trained models are in the `model/` directory:
   - `coco-yolo.pt` - YOLO object detection model
   - `scene-classifier.pth` - Scene classification model

## Configuration

Edit the `config.json` file to configure your photo album:

```json
{
    "init": true,
    "inference": {
        "method": {
            "server": "local",
            "key": null,
            "url": null
        },
        "option": {
            "object_detection": true,
            "scene_classification": true,
            "ocr": true,
            "caption_generation": true
        }
    },
    "folders": [
        "/path/to/your/photos/folder1",
        "/path/to/your/photos/folder2"
    ]
}
```

### Configuration Options

- **inference.option.object_detection**: Enable/disable object detection
- **inference.option.scene_classification**: Enable/disable scene classification
- **inference.option.ocr**: Enable/disable text recognition
- **inference.option.caption_generation**: Enable/disable caption generation
- **folders**: List of folder paths containing your photos

## Usage

1. Start the Flask application:
```bash
python main.py
```

2. Open your web browser and navigate to:
```
http://localhost:5000
```

3. Configure your photo folders:
   - Go to the Configuration page
   - Add folders containing your photos
   - Enable/disable AI features as needed

4. Index your photos:
   - Click "Re-index" to start processing your photos
   - The system will analyze all images in the configured folders
   - Progress will be displayed during indexing

5. Browse and search:
   - View photos organized by objects, scenes, or folders
   - Use the search feature to find photos by:
     - Objects detected in images
     - Scene types
     - Text content (OCR)
     - Natural language descriptions

## Project Structure

```
intelligent-photo-album/
├── main.py                 # Flask application entry point
├── config.json            # Configuration file
├── index.db              # SQLite database for photo index
├── classes/              # Core application modules
│   ├── Album.py         # Album management
│   ├── AppConfig.py     # Configuration handler
│   ├── Folder.py        # Folder operations
│   ├── Hashtag.py       # Hashtag generation
│   ├── Index.py         # Database operations
│   ├── Inference.py     # AI model inference
│   ├── Photo.py         # Photo data model
│   └── Search.py        # Search functionality
├── templates/           # HTML templates
│   ├── index.html      # Home page
│   ├── album.html      # Album view
│   ├── category.html   # Category view
│   ├── search.html     # Search results
│   └── configuration.html  # Settings page
├── model/              # AI models
│   ├── coco-yolo.pt   # YOLO object detection model
│   └── scene-classifier.pth  # Scene classification model
└── trainer/           # Model training notebooks
    ├── coco-yolo-trainer.ipynb
    └── classification-trainer.ipynb
```

## API Endpoints

- `GET /` - Home page with photo albums
- `GET /config` - Configuration page
- `GET /category/<category>` - View photos by category (object/folder/type)
- `GET /album/<type>/<name>` - View specific album
- `POST /search` - Search photos
- `GET /get_image/<image_path>` - Retrieve image
- `GET /get_caption/<image_path>` - Get image caption
- `GET /re-index` - Re-index all photos
- `POST /add-folder` - Add new folder to configuration
- `POST /remove-folder` - Remove folder from configuration
- `POST /update-configuration` - Update inference settings

## Scene Classification Categories

The system can classify photos into the following scene types:
- Architecture
- Art
- Document
- Foods
- Group Photo
- Landscape
- Natural
- Portrait
- Sky
- Transport
- Waterfront

## Object Detection

Supports detection of 80+ object classes including:
- People and animals
- Vehicles (cars, bikes, buses, etc.)
- Furniture (chairs, tables, beds, etc.)
- Food items
- Electronics
- Sports equipment
- And many more...

## Performance Notes

- **First Run**: The first indexing run will take longer as models are loaded and images are processed
- **GPU Acceleration**: CUDA-enabled GPUs significantly speed up inference
- **Batch Processing**: The system processes images one at a time with progress indication
- **Memory Usage**: Keep an eye on GPU memory when processing large image collections

## Troubleshooting

- **CUDA Out of Memory**: Reduce batch size or disable some AI features
- **Model Not Found**: Ensure model files are in the `model/` directory
- **Slow Inference**: Consider using a GPU or disabling some AI features
- **OCR Not Working**: Ensure EasyOCR is properly installed with language packs

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

This project is available for use and modification. Please check with the repository owner for specific license terms.

## Acknowledgments

- [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) for object detection
- [Salesforce BLIP](https://github.com/salesforce/BLIP) for image captioning
- [EasyOCR](https://github.com/JaidedAI/EasyOCR) for optical character recognition
- [spaCy](https://spacy.io/) for natural language processing

## Support

For issues, questions, or contributions, please visit the [GitHub repository](https://github.com/ardfar/intelligent-photo-album).
