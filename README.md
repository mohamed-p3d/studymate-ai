# StudyMate AI

An AI study platform: upload lecture PDFs, ask questions grounded in your own text with page-level
citations, generate summaries, quizzes and flashcards, and plan your study.

Built with React + TypeScript + Vite. Text extraction runs in the browser with pdf.js, retrieval is
hybrid (BM25 over the extracted text plus Gemini embeddings when a key is set), and storage is
IndexedDB so nothing leaves the device. Full written answers use Google Gemini on the free tier with
a key the user pastes into Settings; without a key a local engine returns real excerpts with page
references.

Live: https://mohamed-p3d.github.io/studymate-ai/

Created by Mohamed Mostafa
