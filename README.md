# AI Resume Analyzer (Resumind)

A smart, AI-powered resume analysis tool that provides comprehensive feedback on your resume's ATS compatibility, content quality, structure, and overall effectiveness for specific job applications.

## 🚀 What is Resumind?

Resumind is a modern web application that helps job seekers optimize their resumes for specific positions. Using advanced AI analysis, it evaluates your resume against job descriptions and provides detailed feedback across multiple categories including ATS compatibility, content quality, tone and style, structure, and skills alignment.

## ✨ Features

### 📊 Comprehensive Resume Analysis

- **ATS Score**: Evaluates how well your resume will perform in Applicant Tracking Systems
- **Overall Score**: Calculated based on multiple factors for a complete assessment
- **Category Breakdown**: Detailed scores for Tone & Style, Content, Structure, and Skills

### 🎯 Job-Specific Analysis

- Upload your resume alongside specific job details
- AI analyzes your resume against the actual job description
- Provides targeted improvement suggestions

### 🔒 Secure & Private

- Built on Puter's secure cloud infrastructure
- User authentication and data privacy
- Resume data stored securely in the cloud

## 🛠️ Technologies

### Frontend

- **React 19** - Modern React with latest features
- **React Router 7** - Client-side routing
- **TypeScript** - Type-safe development
- **Tailwind CSS 4** - Utility-first CSS framework
- **Zustand** - Lightweight state management

### Backend & Infrastructure

- **Puter Cloud** - Backend-as-a-Service platform
- **AI Integration** - Advanced AI analysis capabilities
- **File Storage** - Secure cloud file management
- **Key-Value Store** - Data persistence

### Development Tools

- **Vite** - Fast build tool and dev server
- **PDF.js** - PDF processing and conversion
- **React Dropzone** - File upload functionality

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn package manager

### Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd ai-resume-analyzer
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start the development server**

   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` to access the application

## 🔄 How It Works

### 1. **Upload & Setup**

- Upload your resume (PDF format)
- Enter company name, job title, and job description
- The system converts your PDF to an image for AI analysis

### 2. **AI Analysis Process**

- **File Processing**: PDF is uploaded and converted to image format
- **AI Evaluation**: Advanced AI analyzes your resume against the job description
- **Multi-Category Scoring**: Evaluates ATS compatibility, content, structure, tone, and skills
- **Detailed Feedback**: Generates specific improvement suggestions

### 3. **Results & Feedback**

- **Overall Score**: Comprehensive rating out of 100
- **ATS Score**: How well your resume will perform in tracking systems
- **Category Breakdown**: Detailed scores for each evaluation area
- **Actionable Tips**: Specific suggestions for improvement

### 4. **Review & Improve**

- View your resume alongside detailed feedback
- Access specific improvement recommendations
- Track multiple submissions for comparison

## 📁 Project Structure

```
ai-resume-analyzer/
├── app/
│   ├── components/          # React components
│   │   ├── ATS.tsx         # ATS score display
│   │   ├── Details.tsx     # Detailed feedback
│   │   ├── FileUploader.tsx # File upload component
│   │   ├── ResumeCard.tsx  # Resume card display
│   │   ├── ScoreBadge.tsx  # Score indicators
│   │   └── Summary.tsx     # Summary dashboard
│   ├── lib/                # Utility libraries
│   │   ├── pdf2img.ts      # PDF to image conversion
│   │   ├── puter.ts        # Puter cloud integration
│   │   └── utils.ts        # Helper functions
│   ├── routes/             # Application routes
│   │   ├── auth.tsx        # Authentication
│   │   ├── home.tsx        # Dashboard
│   │   ├── resume.tsx      # Resume analysis view
│   │   └── upload.tsx      # Upload page
│   └── root.tsx            # Root component
├── constants/              # Application constants
├── public/                 # Static assets
├── types/                  # TypeScript type definitions
└── package.json           # Dependencies and scripts
```

## 🎨 Key Components

### Score Analysis

- **ScoreGauge**: Visual circular progress indicator
- **ScoreBadge**: Color-coded score badges
- **ATS Component**: Specialized ATS compatibility display

### File Handling

- **FileUploader**: Drag-and-drop file upload
- **PDF Processing**: Automatic PDF to image conversion
- **Image Display**: Secure image rendering

### User Interface

- **Responsive Design**: Works on all device sizes
- **Loading States**: Visual feedback during processing
- **Navigation**: Intuitive routing between pages

## 🔧 Configuration

The application uses Puter Cloud for backend services. No additional configuration is required for basic functionality.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request
