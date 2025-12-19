# Sabbath School iOS - Comprehensive Architecture Analysis

> **Purpose**: This document provides a deep analysis of the Sabbath School iOS app for developers (especially Flutter developers) who want to understand native iOS architecture patterns, caching strategies, text handling, and offline-first design.

---

## Table of Contents

1. [How to Run the App](#1-how-to-run-the-app)
2. [Project Overview](#2-project-overview)
3. [Architecture Pattern](#3-architecture-pattern)
4. [Project Structure](#4-project-structure)
5. [API & Networking Layer](#5-api--networking-layer)
6. [Caching System](#6-caching-system)
7. [Offline-First Strategy](#7-offline-first-strategy)
8. [Text & Content Handling](#8-text--content-handling)
9. [Bible Verses System](#9-bible-verses-system)
10. [User Annotations System](#10-user-annotations-system)
11. [State Management](#11-state-management)
12. [Navigation System](#12-navigation-system)
13. [Dependencies](#13-dependencies)
14. [Key Takeaways for Flutter Developers](#14-key-takeaways-for-flutter-developers)

---

## 1. How to Run the App

### Prerequisites
- macOS (latest recommended)
- Xcode 15+ (latest version)
- Apple Developer Account (free is fine for simulator)
- Git

### Step-by-Step Guide

```bash
# Step 1: Clone the repository (if not already done)
cd ~/Projects  # or your preferred directory
git clone https://github.com/Adventech/sabbath-school-ios.git
cd sabbath-school-ios

# Step 2: Ensure Xcode command line tools are installed
xcode-select --install
```

### Opening in Xcode

```bash
# Step 3: Open the project in Xcode
open "Sabbath School.xcodeproj"
```

### Building & Running

1. **Wait for Package Resolution**: When Xcode opens, it will automatically download Swift Package Manager dependencies. Wait for this to complete (check the status bar at the top).

2. **Select Target**: In the top toolbar, select:
   - Scheme: `Sabbath School`
   - Device: Choose your simulator (e.g., `iPhone 15 Pro`) or your connected device

3. **Build & Run**: Press `Cmd + R` or click the Play button

### Troubleshooting

| Issue | Solution |
|-------|----------|
| Package resolution fails | `File → Packages → Reset Package Caches` |
| Signing errors | `Signing & Capabilities` → Select your Team |
| Build errors after Xcode update | `Product → Clean Build Folder` (`Cmd + Shift + K`) |
| Simulator not showing | `Xcode → Settings → Platforms → Download iOS Simulator` |

### Available Schemes

| Scheme | Description |
|--------|-------------|
| `Sabbath School` | Main iOS app |
| `SabbathSchoolTV` | Apple TV app |
| `SnapshotUITests` | UI testing |

### Notes on Dependencies

The app uses **Swift Package Manager** (not CocoaPods). Dependencies are resolved automatically:
- Alamofire (networking)
- GoogleSignIn (authentication)
- PSPDFKit (PDF viewing) - license included
- Nuke (image loading)
- Cache (disk/memory caching)
- SwiftEntryKit (modals/popups)
- And more...

---

## 2. Project Overview

### What is This App?

**Sabbath School** is a religious educational app by Adventech providing:
- Weekly Bible study lessons
- Multiple language support (40+ languages)
- Offline reading capability
- User annotations (highlights, notes)
- Audio/video content
- PDF documents

### Tech Stack

| Component | Technology |
|-----------|------------|
| UI Framework | SwiftUI |
| Architecture | MVVM |
| Networking | Alamofire |
| Caching | Cache framework + Nuke |
| PDF | PSPDFKit |
| Auth | Google Sign-In, Apple Sign-In |
| Local Storage | UserDefaults + File System |

### Code Statistics

| Metric | Count |
|--------|-------|
| Swift files (main app) | 207 |
| Model files | 73 |
| View files | 85 |
| Supported languages | 40+ |
| Block content types | 21 |

---

## 3. Architecture Pattern

### MVVM (Model-View-ViewModel)

```
┌─────────────────────────────────────────────────────────────┐
│                         VIEW (SwiftUI)                       │
│  ResourceFeedView, DocumentView, SegmentViewBlocks, etc.    │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ @StateObject / @ObservedObject
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    VIEWMODEL (ObservableObject)              │
│  ResourceFeedViewModel, DocumentViewModel, etc.             │
│  - @Published properties for reactive UI updates            │
│  - Business logic                                           │
│  - API calls                                                │
│  - Cache management                                         │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ Codable
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      MODEL (Codable structs)                 │
│  Resource, ResourceDocument, Segment, AnyBlock, etc.        │
└─────────────────────────────────────────────────────────────┘
```

### Key Characteristics

1. **ViewModels use `@MainActor`** - Ensures UI updates happen on main thread
2. **Reactive with `@Published`** - Properties automatically update views
3. **ViewModels own caching** - Each ViewModel manages its own cache storage
4. **Dependency Injection via `@EnvironmentObject`** - Shared managers injected at app root

---

## 4. Project Structure

```
sabbath-school-ios/
├── Sabbath School/                    # Main iOS app (207 files)
│   ├── Application/                   # App entry point
│   │   ├── SabbathSchoolApp.swift    # @main SwiftUI App
│   │   ├── AppDelegateV2.swift       # UIApplicationDelegate
│   │   ├── CustomSceneDelegate.swift # Scene management
│   │   └── Info.plist                # App configuration
│   │
│   ├── API/                          # Networking layer
│   │   ├── API.swift                 # Alamofire sessions + interceptor
│   │   └── APICache.swift            # Cache configuration
│   │
│   ├── Common/                       # Shared code
│   │   ├── Model/                    # Data models (73 files)
│   │   │   ├── Resource.swift        # Main resource model
│   │   │   ├── Segment.swift         # Content segment
│   │   │   ├── AnyBlock.swift        # Type-erased content block
│   │   │   ├── BlockData.swift       # Block metadata
│   │   │   └── Legacy/               # Old API models
│   │   │
│   │   ├── Configuration/            # App configuration (17 files)
│   │   │   ├── Configuration.swift   # Main setup
│   │   │   ├── AccountManager.swift  # Auth management
│   │   │   ├── DownloadManager.swift # Offline downloads
│   │   │   ├── SyncManager.swift     # Cloud sync
│   │   │   ├── ThemeManager.swift    # Light/dark mode
│   │   │   ├── LanguageManager.swift # Multi-language
│   │   │   ├── Preferences.swift     # UserDefaults wrapper
│   │   │   └── Constants.swift       # API endpoints, keys
│   │   │
│   │   ├── Components/               # Reusable UI components
│   │   │   ├── Styler.swift          # Text styling engine
│   │   │   ├── StyleTemplate.swift   # Style configuration
│   │   │   └── InlineAttributedText/ # Rich text rendering
│   │   │
│   │   ├── Extensions/               # Swift extensions
│   │   │   ├── Color.swift           # Theme-aware colors
│   │   │   ├── String.swift          # String utilities
│   │   │   └── Date.swift            # Date formatting
│   │   │
│   │   └── Library/                  # Third-party wrappers
│   │       ├── Downloader.swift      # File download utility
│   │       └── ESTMusicIndicator/    # Audio indicator
│   │
│   ├── View/                         # UI screens (85 files)
│   │   ├── Feed/                     # Resource listing
│   │   │   ├── ResourceFeedView.swift
│   │   │   ├── ResourceFeedViewModel.swift
│   │   │   └── FeedGroupView.swift
│   │   │
│   │   ├── Resource/                 # Resource details
│   │   │   ├── ResourceView.swift
│   │   │   └── ResourceViewModel.swift
│   │   │
│   │   ├── Document/                 # Document reader
│   │   │   ├── DocumentView.swift
│   │   │   ├── DocumentViewModel.swift
│   │   │   └── DocumentPagerView.swift
│   │   │
│   │   ├── Segment/                  # Content blocks (30+ files)
│   │   │   ├── SegmentViewBlocks.swift    # Main renderer
│   │   │   ├── BlockParagraphView.swift   # Text paragraph
│   │   │   ├── BlockHeadingView.swift     # Headings
│   │   │   ├── BlockExcerptView.swift     # Bible excerpts
│   │   │   ├── BlockQuestionView.swift    # Questions
│   │   │   ├── BlockPollView.swift        # Polls
│   │   │   └── ...                        # 21 block types total
│   │   │
│   │   ├── Login/                    # Authentication
│   │   ├── Settings/                 # App settings
│   │   └── Share/                    # Share functionality
│   │
│   └── Resources/                    # Assets
│       ├── Assets.xcassets           # Images, icons
│       ├── Fonts/                    # Custom fonts
│       └── *.lproj/                  # Localizations (40+ languages)
│
├── SabbathSchoolTV/                  # Apple TV app (15 files)
├── Widget/                           # iOS widgets (16 files)
└── Sabbath School.xcodeproj          # Xcode project
```

---

## 5. API & Networking Layer

### Base Configuration

**File**: `Sabbath School/API/API.swift`

```swift
struct Constants {
    struct API {
        #if DEBUG
        static let HOST = "https://sabbath-school-stage.adventech.io"
        #else
        static let HOST = "https://sabbath-school.adventech.io"
        #endif

        static let URL = "\(HOST)/api/v2"
        static let URLv3 = "\(HOST)/api/v3"
    }
}
```

### Two Session Types

```swift
class API {
    // Authenticated requests with token refresh
    static let auth: Session = {
        let interceptor = APIRequestInterceptor()
        return Session(interceptor: interceptor)
    }()

    // Regular requests without auth
    static let session: Session = Session.default
}
```

### Request Interceptor Pattern

The `APIRequestInterceptor` handles:
1. **Token Injection** - Adds `x-ss-auth-access-token` header
2. **401 Handling** - Automatic token refresh on unauthorized
3. **Retry Logic** - Up to 3 retries with 2-second delay

```swift
class APIRequestInterceptor: RequestInterceptor {
    func adapt(_ urlRequest: URLRequest, ...) {
        // Inject auth token into request headers
        urlRequest.setValue(token, forHTTPHeaderField: "x-ss-auth-access-token")
    }

    func retry(_ request: Request, dueTo error: Error, ...) {
        // If 401, refresh token and retry
        if statusCode == 401 {
            // Call /auth/refresh endpoint
            // Retry original request
        }
    }
}
```

### API Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /api/v2/auth/signin/{type}` | Social login (google/apple) |
| `POST /api/v2/auth/refresh` | Token refresh |
| `GET /api/v3/resources/index.json` | Available resources |
| `GET /api/v3/{lang}/{type}/index.json` | Resource feed |
| `GET /api/v3/{resourceIndex}/{docIndex}/index.json` | Document content |
| `GET /api/v3/{resourceIndex}/pdf.json` | PDF metadata |
| `GET /api/v3/{resourceIndex}/video.json` | Video metadata |

### Data Flow: API to UI

```
1. View appears → triggers ViewModel.load()
2. ViewModel checks cache first
3. If cached → update @Published property → UI renders
4. Meanwhile, API.session.request(url) fires
5. Response arrives → decode with Codable
6. Update @Published property → UI re-renders
7. Save to cache for next time
```

### Flutter Equivalent

| iOS (Swift) | Flutter |
|-------------|---------|
| Alamofire | dio, http |
| RequestInterceptor | dio Interceptor |
| Codable | json_serializable, freezed |
| @Published | StateNotifier, Riverpod |

---

## 6. Caching System

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    CACHING LAYERS                            │
├─────────────────────────────────────────────────────────────┤
│  Layer 1: Memory Cache (fastest)                            │
│  - 10,000 objects limit                                     │
│  - Cleared on app termination                               │
├─────────────────────────────────────────────────────────────┤
│  Layer 2: Disk Cache (persistent)                           │
│  - 500GB limit (effectively unlimited)                      │
│  - Never expires (manual invalidation)                      │
├─────────────────────────────────────────────────────────────┤
│  Layer 3: Image Cache (Nuke)                                │
│  - 200MB disk limit                                         │
│  - Automatic LRU eviction                                   │
├─────────────────────────────────────────────────────────────┤
│  Layer 4: UserDefaults (preferences)                        │
│  - Small key-value pairs                                    │
│  - Account, settings, language                              │
├─────────────────────────────────────────────────────────────┤
│  Layer 5: File System (large files)                         │
│  - Downloaded PDFs                                          │
│  - Audio/video files                                        │
└─────────────────────────────────────────────────────────────┘
```

### Cache Framework Configuration

**File**: `Sabbath School/API/APICache.swift`

```swift
class APICache: NSObject {
    static var storage: Storage<String, String>?

    static func configure() {
        let diskConfig = DiskConfig(
            name: "Disk",
            expiry: .never,           // Never auto-expire
            maxSize: 1024*1024*1024*500  // 500GB
        )

        let memoryConfig = MemoryConfig(
            expiry: .never,
            countLimit: 10000,        // Max 10k objects
            totalCostLimit: 0         // No cost limit
        )

        self.storage = try? Storage(
            diskConfig: diskConfig,
            memoryConfig: memoryConfig,
            transformer: TransformerFactory.forCodable(ofType: String.self)
        )
    }
}
```

### ViewModel Cache Pattern

Each ViewModel maintains its own typed cache:

```swift
@MainActor
class ResourceFeedViewModel: ObservableObject {
    @Published var feed: ResourceFeed? = nil

    // Typed cache storage
    private static var storage: Storage<String, ResourceFeed>?

    func retrieveFeed(language: String) async {
        let url = "\(Constants.API.URLv3)/\(language)/ss/index.json"

        // 1. Try cache first (instant UI)
        if let cached = try? Self.storage?.object(forKey: url) {
            self.feed = cached
        }

        // 2. Fetch from network (background)
        API.session.request(url)
            .responseDecodable(of: ResourceFeed.self) { response in
                guard let feed = response.value else { return }
                self.feed = feed

                // 3. Update cache
                try? Self.storage?.setObject(feed, forKey: url)
            }
    }

    static func clearAllCache() {
        try? storage?.removeAll()
    }
}
```

### Image Caching with Nuke

**File**: `Sabbath School/Common/Configuration/Configuration.swift`

```swift
static func configureCache() {
    let dataCache = try! DataCache(name: Constants.DefaultKey.appGroupName)
    dataCache.sizeLimit = 200 * 1024 * 1024  // 200MB

    ImagePipeline.shared = ImagePipeline {
        $0.dataLoader = DataLoader()
        $0.dataCache = dataCache
        $0.imageCache = ImageCache.shared
    }
}
```

### Cache Invalidation

```swift
static func clearAllCache() {
    // Clear URL cache
    URLCache.shared.removeAllCachedResponses()

    // Clear image cache
    ImageCache.shared.removeAll()

    // Clear data cache
    dataCache.removeAll()

    // Clear ViewModel caches
    ResourceInfoViewModel.clearAllCache()
    ResourceFeedViewModel.clearAllCache()
    DocumentViewModel.clearAllCache()
    // ... etc

    // Remove downloaded files
    Downloader.removeAllDownloadedFiles()
}
```

### Flutter Equivalent

| iOS | Flutter |
|-----|---------|
| Cache framework | hive, isar, drift |
| Nuke (images) | cached_network_image |
| UserDefaults | shared_preferences |
| FileManager | path_provider + dart:io |

---

## 7. Offline-First Strategy

### Download Manager

**File**: `Sabbath School/Common/Configuration/DownloadManager.swift`

Handles complete resource download for offline use:

```swift
class DownloadManager: ObservableObject {
    @Published var downloads: [String: DownloadItem] = [:]

    // Storage for each content type
    private static var resourceStorage: Storage<String, Resource>?
    private static var documentStorage: Storage<String, ResourceDocument>?
    private static var segmentStorage: Storage<String, Segment>?
    private static var pdfAuxStorage: Storage<String, [PDFAux]>?
    private static var videoAuxStorage: Storage<String, [VideoAux]>?
    private static var audioAuxStorage: Storage<String, [Audio]>?

    func download(resourceId: String, resourceIndex: String) {
        // Downloads:
        // 1. Resource metadata (JSON)
        // 2. All documents (JSON)
        // 3. All segments (JSON)
        // 4. PDF files (actual files)
        // 5. Cover images (via Nuke)
        // 6. Video/Audio metadata
    }
}
```

### Download Item Tracking

```swift
struct DownloadItem: Codable {
    let id: String
    var status: DownloadStatus
    var retryCount: Int

    enum DownloadStatus {
        case idle
        case downloading
        case completed
        case failed
    }
}
```

### Sync Manager (User Data)

**File**: `Sabbath School/Common/Configuration/SyncManager.swift`

Handles offline user annotations with eventual sync:

```swift
class SyncManager {
    private static var localInputStorage: Storage<String, [LocalUserInput]>?

    // Save locally with sync status
    func saveLocalInput(documentIndex: String, userInput: AnyUserInput, syncStatus: Bool = false) {
        let localInput = LocalUserInput(
            id: UUID().uuidString,
            synced: syncStatus,
            userInput: userInput
        )
        // Store locally
    }

    // Get unsynced items for background upload
    func getAllUnsyncedLocalInputs(documentId: String) -> [LocalUserInput] {
        return inputs.filter { !$0.synced }
    }

    // Mark as synced after server confirms
    func markAsSynced(documentIndex: String, localUserInputUUID: String) {
        // Update sync status
    }
}
```

### Offline Data Model

```swift
struct LocalUserInput: Codable {
    let id: String
    var synced: Bool          // false = needs upload
    let userInput: AnyUserInput
}
```

### Offline-First Pattern Summary

```
1. USER OPENS SCREEN
   └── Check local cache → Display immediately
   └── Fetch from network → Update UI + cache

2. USER CREATES ANNOTATION
   └── Save locally with synced: false
   └── Update UI immediately
   └── Queue for background sync

3. BACKGROUND SYNC (when online)
   └── Get all unsynced items
   └── Upload to server
   └── On success → mark as synced

4. DOWNLOAD FOR OFFLINE
   └── Download all JSON metadata
   └── Download all PDF/media files
   └── Store in typed caches
   └── Track progress per resource
```

### Flutter Equivalent

| iOS | Flutter |
|-----|---------|
| DownloadManager | flutter_downloader, background_fetch |
| SyncManager | Custom sync service + connectivity_plus |
| LocalUserInput | Hive/Isar with sync flag |

---

## 8. Text & Content Handling

### Block-Based Content Architecture

Content is structured as a hierarchy of typed blocks:

```
Document
└── Segment (daily reading)
    └── Blocks (content units)
        ├── Paragraph (text)
        ├── Heading (h1-h6)
        ├── Blockquote
        ├── Image
        ├── Video
        ├── Audio
        ├── List
        ├── Table
        ├── Question (interactive)
        ├── MultipleChoice (interactive)
        ├── Poll (interactive)
        ├── Checklist (interactive)
        ├── Excerpt (Bible verses)
        ├── Reference
        ├── Appeal (CTA)
        ├── Collapse (expandable)
        └── HR (divider)
```

### Block Protocol

```swift
protocol BlockProtocol: Codable, Identifiable, Hashable {
    var id: String { get }
    var type: BlockType { get }
    var style: BlockStyle? { get }
    var data: BlockData? { get }
    var nested: Bool? { get }
}

enum BlockType: String, Codable {
    case paragraph, heading, blockquote, image, video, audio
    case list, table, question, multipleChoice, poll, checklist
    case excerpt, reference, appeal, collapse, hr, story
    case unknown
}
```

### Type-Erased Block Container

```swift
struct AnyBlock: BlockProtocol {
    let id: String
    let type: BlockType
    let style: BlockStyle?
    let data: BlockData?

    // Decoded content varies by type
    let paragraph: Paragraph?
    let heading: Heading?
    let image: Image?
    let excerpt: Excerpt?
    // ... etc
}
```

### Paragraph Block (Most Common)

```swift
struct Paragraph: BlockProtocol {
    let id: String
    let type: BlockType
    let style: BlockStyle?
    let data: BlockData?
    let markdown: String      // Raw markdown text
    let nested: Bool?
}
```

### Markdown to Styled Text Pipeline

```
1. Raw Markdown String
   "Some **bold** text with [link](url)"

2. Swift AttributedString Parser
   AttributedString(markdown: text, including: \.sspmApp)

3. Custom Attribute Processing
   - Apply inline styles (color, font, size)
   - Handle custom URLs (sspmBible://, sspmEGW://)
   - Apply highlights/underlines

4. Final Styled AttributedString
   Rendered in SwiftUI Text view
```

### Styling System

**File**: `Sabbath School/Common/Components/Styler.swift`

```swift
struct Styler {
    static func getStyledText(
        _ text: String,
        _ style: Style?,
        _ template: StyleTemplate,
        _ block: AnyBlock? = nil
    ) -> AttributedString {
        // 1. Parse markdown
        var attrString = try! AttributedString(
            markdown: text,
            including: \.sspmApp
        )

        // 2. Apply template defaults
        attrString = applyDefaults(attrString, template)

        // 3. Apply block-specific styles
        attrString = applyBlockStyles(attrString, style, block)

        // 4. Process inline custom attributes
        attrString = annotateCustomAttributes(attrString, style, template)

        return attrString
    }
}
```

### Style Template

```swift
struct BlockStyleTemplate: StyleTemplate {
    var textColorDefault: Color = .primary
    var textSizeDefault: CGFloat = 16
    var textTypefaceDefault: String = "Lato-Regular"
    var textAlignmentDefault: TextAlignment = .leading

    var textColorEnabled: Bool = true
    var textSizeEnabled: Bool = true
    var textTypefaceEnabled: Bool = true
    var textLinksEnabled: Bool = true
    var textOffsetEnabled: Bool = false  // superscript/subscript
}
```

### Theme Support

```swift
enum ReaderStyle.Theme {
    case light
    case sepia
    case dark
    case auto
}

// Theme-aware colors
static func backgroundColor(theme: ReaderStyle.Theme) -> Color {
    switch theme {
    case .light: return .white
    case .sepia: return Color.sepia100
    case .dark: return Color.gray900
    case .auto: return Helper.isDarkMode() ? .gray900 : .white
    }
}
```

### Flutter Equivalent

| iOS | Flutter |
|-----|---------|
| AttributedString | TextSpan, RichText |
| Markdown parsing | flutter_markdown, markdown |
| BlockProtocol | Sealed class/Freezed union |
| StyleTemplate | ThemeExtension |

---

## 9. Bible Verses System

### How Bible Verses Work

The app uses custom URL protocols to link text to Bible content:

```
Text: "Read John 3:16 for more context"
             ↓ (tapped)
URL: sspmBible://john-3-16
             ↓ (intercepted)
Modal: Shows Bible verse with version selector
```

### Excerpt Block (Bible Container)

```swift
struct Excerpt: BlockProtocol {
    let id: String
    let type: BlockType
    let style: BlockStyle?
    let data: BlockData?
    let options: [String]           // ["NKJV", "NIV", "ESV", ...]
    let items: [ExcerptItem]        // Content per version
}

struct ExcerptItem: BlockProtocol {
    let id: String
    let option: String              // "NKJV"
    let items: [AnyBlock]           // Verse content blocks
}
```

### Block Data (Embedded Bible References)

```swift
struct BlockData: Codable {
    // Dictionary keyed by URL host
    let bible: [String: Excerpt]?      // sspmBible://host → Excerpt
    let egw: [String: [AnyBlock]]?     // sspmEGW://host → EGW content
    let completion: [String: CompletionData]?  // sspmCompletion://id
}
```

### Custom URL Handling

**File**: `Sabbath School/Common/Components/InlineAttributedText.swift`

```swift
private func handleURL(url: URL) {
    guard let host = url.host, let data = block.data else { return }

    if url.absoluteString.contains("sspmBible") {
        // Bible verse tapped
        if let bible = data.bible?[host] {
            showBibleModal(bible: bible)
        }
    }
    else if url.absoluteString.contains("sspmEGW") {
        // Ellen G. White reference tapped
        if let paragraphs = data.egw?[host] {
            showEGWModal(paragraphs: paragraphs)
        }
    }
    else if url.absoluteString.contains("sspmCompletion") {
        // Fill-in-the-blank tapped
        if let completion = data.completion?[host] {
            showCompletionModal(completion: completion)
        }
    }
}
```

### Bible Version Selection

```swift
struct BlockExcerptView: View {
    let block: Excerpt
    @State private var selectedOption: String

    init(block: Excerpt) {
        self.block = block
        // Load user's preferred version from UserDefaults
        let preferred = Preferences.getPreferredBibleVersion()
        _selectedOption = State(initialValue: preferred ?? block.options.first!)
    }

    var body: some View {
        VStack {
            // Version selector pills
            HStack {
                ForEach(block.options, id: \.self) { option in
                    Button(option) {
                        selectedOption = option
                        Preferences.setPreferredBibleVersion(option)
                    }
                }
            }

            // Selected version content
            if let item = block.items.first(where: { $0.option == selectedOption }) {
                ForEach(item.items) { block in
                    BlockRenderer(block: block)
                }
            }
        }
    }
}
```

### Flutter Equivalent

For Flutter, you could implement this pattern:

```dart
// Custom URL scheme handler
class BibleLinkHandler {
  void handleTap(String url) {
    final uri = Uri.parse(url);

    if (uri.scheme == 'sspmbible') {
      final verseId = uri.host;
      showBibleModal(verseId);
    }
  }
}

// In markdown/rich text renderer
GestureDetector(
  onTap: () => BibleLinkHandler().handleTap(link.url),
  child: Text(link.text, style: linkStyle),
)
```

---

## 10. User Annotations System

### Annotation Types

```swift
// Highlight (background color)
struct UserInputHighlight: Codable {
    let startIndex: Int
    let endIndex: Int
    let length: Int
    let color: HighlightColor
}

// Underline
struct UserInputUnderline: Codable {
    let startIndex: Int
    let endIndex: Int
    let length: Int
    let color: HighlightColor
}

// Inline Comment (attached to text range)
struct UserInputInlineComment: Codable {
    let id: String
    let startIndex: Int
    let endIndex: Int
    let length: Int
    var color: HighlightColor
    var comment: String
}

// Block Comment (attached to paragraph)
struct BlockComment: Codable {
    let blockId: String
    let comment: String
}

// 7-color palette
enum HighlightColor: String, Codable {
    case blue, yellow, orange, green, purple, brown, red
}
```

### Paragraph ViewModel

Each paragraph maintains its own annotation state:

```swift
class ParagraphViewModel: ObservableObject {
    @Published var highlights: [UserInputHighlight] = []
    @Published var underlines: [UserInputUnderline] = []
    @Published var inlineComments: [UserInputInlineComment] = []
    @Published var comment: String = ""
    @Published var completion: [String: String] = [:]  // fill-in-the-blank

    func addHighlight(range: NSRange, color: HighlightColor) {
        let highlight = UserInputHighlight(
            startIndex: range.location,
            endIndex: range.location + range.length,
            length: range.length,
            color: color
        )
        highlights.append(highlight)
        saveToSync()
    }
}
```

### Text Selection Menu

**File**: `InlineAttributedText.swift`

When user selects text, a custom menu appears:

```swift
func textView(_ textView: UITextView,
              editMenuForTextIn range: NSRange,
              suggestedActions: [UIMenuElement]) -> UIMenu? {

    // Highlight colors submenu
    let highlightMenu = UIMenu(title: "Highlight", children:
        HighlightColor.allCases.map { color in
            UIAction(title: color.rawValue) { _ in
                onHighlight?(range, color)
            }
        }
    )

    // Underline colors submenu
    let underlineMenu = UIMenu(title: "Underline", children:
        HighlightColor.allCases.map { color in
            UIAction(title: color.rawValue) { _ in
                onUnderline?(range, color)
            }
        }
    )

    // Add comment action
    let commentAction = UIAction(title: "Comment") { _ in
        onInlineComment?(range, nil)
    }

    return UIMenu(children: [highlightMenu, underlineMenu, commentAction])
}
```

### Applying Annotations to Text

```swift
private func applyAnnotations() {
    var attrString = originalAttributedString

    // Apply highlights
    for highlight in highlights {
        let range = NSRange(location: highlight.startIndex, length: highlight.length)
        if let swiftRange = Range(range, in: attrString) {
            let color = highlightColorMap[highlight.color]
            attrString[swiftRange].backgroundColor = color.opacity(0.15)
            attrString[swiftRange].foregroundColor = color
        }
    }

    // Apply underlines
    for underline in underlines {
        let range = NSRange(location: underline.startIndex, length: underline.length)
        if let swiftRange = Range(range, in: attrString) {
            attrString[swiftRange].underlineStyle = .single
            attrString[swiftRange].underlineColor = underlineColorMap[underline.color]
        }
    }

    self.displayedAttributedString = attrString
}
```

### Sync Pattern

```
1. User adds highlight
2. Save to ParagraphViewModel
3. Persist to SyncManager with synced: false
4. UI updates immediately
5. Background: upload to server
6. On success: mark synced: true
```

### Flutter Equivalent

```dart
// Annotation model
@freezed
class TextAnnotation with _$TextAnnotation {
  factory TextAnnotation.highlight({
    required int start,
    required int end,
    required HighlightColor color,
  }) = HighlightAnnotation;

  factory TextAnnotation.underline({
    required int start,
    required int end,
    required HighlightColor color,
  }) = UnderlineAnnotation;
}

// Apply to TextSpan
TextSpan buildAnnotatedSpan(String text, List<TextAnnotation> annotations) {
  // Build spans with appropriate styles based on annotations
}
```

---

## 11. State Management

### SwiftUI Property Wrappers

| Wrapper | Purpose | Flutter Equivalent |
|---------|---------|-------------------|
| `@State` | Local view state | `useState` (hooks), `StatefulWidget` |
| `@Binding` | Two-way binding to parent | Callback + value |
| `@StateObject` | View-owned ObservableObject | `Provider.autoDispose` |
| `@ObservedObject` | External ObservableObject | `Consumer`, `watch` |
| `@EnvironmentObject` | Dependency injection | `Provider`, `Riverpod` |
| `@Published` | Observable property | `StateNotifier`, `ChangeNotifier` |
| `@AppStorage` | Persistent UserDefaults | `SharedPreferences` |

### Global Managers (Injected at App Root)

```swift
@main
struct SabbathSchoolApp: App {
    @StateObject private var accountManager = AccountManager()
    @StateObject private var languageManager = LanguageManager()
    @StateObject private var downloadManager = DownloadManager()
    @StateObject private var themeManager = ThemeManager()
    @StateObject private var audioPlayback = AudioPlaybackV2()
    @StateObject private var screenSizeMonitor = ScreenSizeMonitor()

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environmentObject(accountManager)
                .environmentObject(languageManager)
                .environmentObject(downloadManager)
                .environmentObject(themeManager)
                .environmentObject(audioPlayback)
                .environmentObject(screenSizeMonitor)
        }
    }
}
```

### ViewModel Pattern

```swift
@MainActor
class DocumentViewModel: ObservableObject {
    // Published properties trigger UI updates
    @Published var document: ResourceDocument? = nil
    @Published var isLoading: Bool = false
    @Published var error: Error? = nil

    // Cache storage
    private static var storage: Storage<String, ResourceDocument>?

    func loadDocument(index: String) async {
        isLoading = true
        defer { isLoading = false }

        // Load from cache or network
        do {
            document = try await fetchDocument(index)
        } catch {
            self.error = error
        }
    }
}
```

### Usage in View

```swift
struct DocumentView: View {
    @StateObject private var viewModel = DocumentViewModel()
    @EnvironmentObject private var themeManager: ThemeManager

    let documentIndex: String

    var body: some View {
        Group {
            if viewModel.isLoading {
                LoadingView()
            } else if let doc = viewModel.document {
                DocumentContent(document: doc)
            } else if let error = viewModel.error {
                ErrorView(error: error)
            }
        }
        .task {
            await viewModel.loadDocument(index: documentIndex)
        }
    }
}
```

---

## 12. Navigation System

### Type-Safe Navigation

**File**: `Sabbath School/View/Feed/ResourceFeedView.swift`

```swift
enum NavigationStep: Hashable {
    case resource(Resource)
    case document(ResourceDocument, Resource, Style?)
    case author(AuthorLink)
    case category(CategoryLink)
    case seeAll(FeedGroup)
    case settings
}

struct ResourceFeedView: View {
    @State private var path = NavigationPath()

    var body: some View {
        NavigationStack(path: $path) {
            FeedContent()
                .navigationDestination(for: NavigationStep.self) { step in
                    switch step {
                    case .resource(let resource):
                        ResourceView(resource: resource, path: $path)
                    case .document(let doc, let resource, let style):
                        DocumentView(document: doc, resource: resource, style: style)
                    case .author(let author):
                        AuthorFeedView(author: author)
                    case .category(let category):
                        CategoryFeedView(category: category)
                    case .seeAll(let group):
                        FeedSeeAllView(group: group)
                    case .settings:
                        SettingsView()
                    }
                }
        }
    }
}
```

### Tab Navigation

```swift
enum TabSelection: String {
    case ss = "ss"         // Sabbath School
    case aij = "aij"       // Adventist In-Depth
    case devo = "devo"     // Devotional
    case pm = "pm"         // Prayer Ministry
    case profile = "profile"
    case explore = "explore"
}

struct ContentView: View {
    @State private var selectedTab: TabSelection = .ss

    var body: some View {
        TabView(selection: $selectedTab) {
            ResourceFeedView(resourceType: .ss)
                .tabItem { Label("Lessons", systemImage: "book") }
                .tag(TabSelection.ss)

            ResourceFeedView(resourceType: .devo)
                .tabItem { Label("Devotional", systemImage: "heart") }
                .tag(TabSelection.devo)

            // ... more tabs
        }
    }
}
```

### Deep Linking

```swift
func handleDeepLink(url: URL) {
    // Parse URL: sabbathschool://resource/en/2024-01/01
    guard let components = URLComponents(url: url, resolvingAgainstBaseURL: false) else { return }

    let pathComponents = components.path.split(separator: "/")

    if pathComponents.first == "resource" {
        let language = String(pathComponents[1])
        let resourceIndex = String(pathComponents[2])
        // Navigate to resource
        path.append(NavigationStep.resource(resourceId: resourceIndex))
    }
}
```

### Flutter Equivalent

| iOS | Flutter |
|-----|---------|
| NavigationStack | GoRouter, auto_route |
| NavigationPath | Router state |
| .navigationDestination | Route definitions |
| TabView | BottomNavigationBar, NavigationRail |
| Deep linking | go_router deep links |

---

## 13. Dependencies

### Swift Package Manager Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| **Alamofire** | 5.8.1 | HTTP networking |
| **Cache** | 6.2.0 | Disk/memory caching |
| **Nuke** | 12.8.0 | Image loading & caching |
| **GoogleSignIn** | 6.0.0 | Google authentication |
| **PSPDFKit** | 14.2.1 | PDF viewing & annotation |
| **SwiftEntryKit** | 1.2.7 | Modal/popup presentation |
| **SwiftDate** | 6.3.1 | Date handling |
| **SwiftAudio** | 1.1.0 | Audio playback |
| **FontBlaster** | 5.3.0 | Custom font loading |
| **Hue** | 5.0.1 | Color utilities |
| **QuickLayout** | 3.0.1 | Auto Layout helpers |

### Flutter Equivalents

| iOS Package | Flutter Package |
|-------------|-----------------|
| Alamofire | dio |
| Cache | hive, isar |
| Nuke | cached_network_image |
| GoogleSignIn | google_sign_in |
| PSPDFKit | syncfusion_flutter_pdfviewer, pdfx |
| SwiftEntryKit | flutter_portal, overlay_support |
| SwiftDate | intl |
| SwiftAudio | just_audio, audioplayers |
| FontBlaster | google_fonts (or asset fonts) |

---

## 14. Key Takeaways for Flutter Developers

### Architecture Patterns to Adopt

1. **Cache-First Pattern**
   ```dart
   Future<Data> loadData() async {
     // 1. Show cached data immediately
     final cached = await cache.get(key);
     if (cached != null) emit(DataLoaded(cached));

     // 2. Fetch fresh data in background
     final fresh = await api.fetch();
     await cache.set(key, fresh);
     emit(DataLoaded(fresh));
   }
   ```

2. **Block-Based Content**
   ```dart
   sealed class ContentBlock {
     factory ContentBlock.fromJson(Map<String, dynamic> json) {
       return switch (json['type']) {
         'paragraph' => ParagraphBlock.fromJson(json),
         'heading' => HeadingBlock.fromJson(json),
         'image' => ImageBlock.fromJson(json),
         _ => UnknownBlock(),
       };
     }
   }
   ```

3. **Offline-First Sync**
   ```dart
   class SyncManager {
     Future<void> saveLocal(UserInput input) async {
       await localDb.save(input.copyWith(synced: false));
       _syncQueue.add(input);
     }

     Future<void> processQueue() async {
       for (final item in await localDb.getUnsynced()) {
         try {
           await api.upload(item);
           await localDb.markSynced(item.id);
         } catch (_) {
           // Will retry next time
         }
       }
     }
   }
   ```

4. **Type-Safe Navigation**
   ```dart
   // With go_router
   GoRoute(
     path: '/resource/:id',
     builder: (context, state) {
       final resource = state.extra as Resource;
       return ResourceScreen(resource: resource);
     },
   )
   ```

5. **ViewModel with Reactive State**
   ```dart
   // With Riverpod
   @riverpod
   class DocumentViewModel extends _$DocumentViewModel {
     @override
     AsyncValue<Document> build(String documentId) async {
       // Check cache first
       final cached = await ref.read(cacheProvider).get(documentId);
       if (cached != null) return AsyncData(cached);

       // Fetch from API
       return await ref.read(apiProvider).getDocument(documentId);
     }
   }
   ```

### Key Differences: iOS vs Flutter

| Aspect | iOS (This App) | Flutter Recommendation |
|--------|----------------|----------------------|
| UI Framework | SwiftUI (declarative) | Flutter (declarative) - similar! |
| State | @Published + ObservableObject | Riverpod / Bloc |
| DI | @EnvironmentObject | Provider / get_it |
| Caching | Cache framework | Hive / Isar |
| Images | Nuke | cached_network_image |
| HTTP | Alamofire | Dio |
| JSON | Codable | freezed + json_serializable |
| Navigation | NavigationStack | GoRouter |
| PDF | PSPDFKit ($$$) | syncfusion_flutter_pdfviewer |

### Features You Should Implement

1. **Multi-tier caching** (memory + disk)
2. **Offline-first with sync queue**
3. **Block-based rich content rendering**
4. **Custom URL schemes for in-app linking**
5. **Text annotations (highlight, underline, comment)**
6. **Bible version preference persistence**
7. **Theme support (light/dark/sepia)**
8. **Download manager for offline bundles**
9. **Type-safe navigation**
10. **Request interceptor for auth token refresh**

---

## Appendix: File Reference

### Core Files to Study

| File | What to Learn |
|------|---------------|
| `API/API.swift` | Request interceptor, token refresh |
| `API/APICache.swift` | Cache configuration |
| `Configuration/DownloadManager.swift` | Offline download strategy |
| `Configuration/SyncManager.swift` | Offline sync pattern |
| `Components/Styler.swift` | Rich text styling |
| `Components/InlineAttributedText.swift` | Custom URL handling, annotations |
| `View/Document/DocumentViewModel.swift` | ViewModel + cache pattern |
| `View/Segment/SegmentViewBlocks.swift` | Block renderer |
| `View/Segment/BlockExcerptView.swift` | Bible version selector |
| `Model/AnyBlock.swift` | Type-erased content blocks |

---

*Document generated for Flutter developers studying native iOS architecture patterns.*
*Last updated: December 2024*
