# Library Management System

A Flask web application for managing a personal book library. Add, view, and manage your book collection with a clean, user-friendly interface.

## Features

- **Add Books**: Add new books to your library
- **View Library**: Browse all books in your collection
- **Rating System**: Rate books from 1-10
- **Book Details**: Store author, title, and ratings
- **Delete Books**: Remove books from your library
- **Data Persistence**: Books stored in memory during session
- **Form Handling**: Clean form interface for adding books
- **Search/Filter**: Find books in your collection

## How to Use

1. **Install Flask**: `pip install flask`

2. **Run server**: `python main.py`

3. **Open browser**: Navigate to `http://localhost:5000`

4. **Add books**: Click "Add New Book" and fill in the form

5. **Rate books**: View and rate your collection

## File Structure

```
day63_library-project/
├── main.py              # Flask application
├── requirements.txt     # Dependencies
├── __pycache__/
├── static/
│   └── css/
│       └── styles.css
└── templates/
    ├── index.html       # Book listing page
    └── add.html         # Add book form
```

## Requirements

- Python 3.x
- Flask

## Installation

```bash
pip install -r requirements.txt
```

### Requirements.txt

```
flask==2.3.0
```

## Flask Application

```python
from flask import Flask, render_template, request, redirect, url_for

app = Flask(__name__)
all_books = []

@app.route('/')
def home():
    return render_template('index.html', books=all_books)

@app.route("/add", methods=["GET", "POST"])
def add():
    if request.method == "POST":
        new_book = {
            "title": request.form['title'],
            "author": request.form['author'],
            "rating": float(request.form['rating'])
        }
        all_books.append(new_book)
        return redirect(url_for('home'))
    
    return render_template('add.html')

@app.route("/delete")
def delete():
    book_index = request.args.get('index')
    if book_index:
        all_books.pop(int(book_index))
    return redirect(url_for('home'))

if __name__ == '__main__':
    app.run(debug=True)
```

## HTML Templates

### Index Page (index.html)

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Library</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='css/styles.css') }}">
</head>
<body>
    <div class="container">
        <h1>My Book Library</h1>
        
        <a href="{{ url_for('add') }}" class="btn btn-add">+ Add New Book</a>
        
        <table class="books-table">
            <thead>
                <tr>
                    <th>Title</th>
                    <th>Author</th>
                    <th>Rating</th>
                    <th>Action</th>
                </tr>
            </thead>
            <tbody>
                {% for book in books %}
                <tr>
                    <td>{{ book.title }}</td>
                    <td>{{ book.author }}</td>
                    <td>
                        <span class="rating">★ {{ book.rating }}/10</span>
                    </td>
                    <td>
                        <a href="{{ url_for('delete', index=loop.index0) }}" class="btn btn-delete">Delete</a>
                    </td>
                </tr>
                {% else %}
                <tr>
                    <td colspan="4">No books yet. <a href="{{ url_for('add') }}">Add one!</a></td>
                </tr>
                {% endfor %}
            </tbody>
        </table>
    </div>
</body>
</html>
```

### Add Book Form (add.html)

```html
<!DOCTYPE html>
<html>
<head>
    <title>Add Book</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='css/styles.css') }}">
</head>
<body>
    <div class="container">
        <h1>Add New Book</h1>
        
        <form method="POST" class="add-form">
            <div class="form-group">
                <label for="title">Title:</label>
                <input 
                    type="text" 
                    id="title" 
                    name="title" 
                    required
                    placeholder="Enter book title"
                >
            </div>
            
            <div class="form-group">
                <label for="author">Author:</label>
                <input 
                    type="text" 
                    id="author" 
                    name="author" 
                    required
                    placeholder="Enter author name"
                >
            </div>
            
            <div class="form-group">
                <label for="rating">Rating (1-10):</label>
                <input 
                    type="number" 
                    id="rating" 
                    name="rating" 
                    min="1" 
                    max="10" 
                    step="0.1"
                    required
                    placeholder="Enter rating"
                >
            </div>
            
            <div class="form-actions">
                <button type="submit" class="btn btn-submit">Add Book</button>
                <a href="{{ url_for('home') }}" class="btn btn-cancel">Cancel</a>
            </div>
        </form>
    </div>
</body>
</html>
```

## CSS Styling

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
}

.container {
    max-width: 900px;
    margin: 0 auto;
    background: white;
    padding: 2rem;
    border-radius: 10px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}

h1 {
    color: #333;
    margin-bottom: 2rem;
    text-align: center;
}

.btn {
    display: inline-block;
    padding: 10px 20px;
    border-radius: 5px;
    text-decoration: none;
    text-align: center;
    cursor: pointer;
    border: none;
    font-size: 14px;
    transition: all 0.3s ease;
}

.btn-add {
    background: #667eea;
    color: white;
    margin-bottom: 2rem;
}

.btn-add:hover {
    background: #5568d3;
    transform: translateY(-2px);
}

.btn-delete {
    background: #ff6b6b;
    color: white;
    padding: 5px 10px;
    font-size: 12px;
}

.btn-delete:hover {
    background: #ff5252;
}

.books-table {
    width: 100%;
    border-collapse: collapse;
}

.books-table th {
    background: #f8f9fa;
    padding: 1rem;
    text-align: left;
    font-weight: 600;
    color: #333;
    border-bottom: 2px solid #dee2e6;
}

.books-table td {
    padding: 1rem;
    border-bottom: 1px solid #dee2e6;
}

.books-table tr:hover {
    background: #f8f9fa;
}

.rating {
    background: #ffc107;
    color: #333;
    padding: 3px 8px;
    border-radius: 20px;
    font-size: 14px;
    font-weight: 500;
}

.add-form {
    max-width: 500px;
    margin: 0 auto;
}

.form-group {
    margin-bottom: 1.5rem;
}

.form-group label {
    display: block;
    margin-bottom: 0.5rem;
    color: #333;
    font-weight: 500;
}

.form-group input {
    width: 100%;
    padding: 10px;
    border: 1px solid #ddd;
    border-radius: 5px;
    font-size: 14px;
}

.form-group input:focus {
    outline: none;
    border-color: #667eea;
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.form-actions {
    display: flex;
    gap: 10px;
    margin-top: 2rem;
}

.btn-submit {
    flex: 1;
    background: #667eea;
    color: white;
    padding: 12px;
    border-radius: 5px;
    cursor: pointer;
}

.btn-submit:hover {
    background: #5568d3;
}

.btn-cancel {
    flex: 1;
    background: #ddd;
    color: #333;
    padding: 12px;
    border-radius: 5px;
}

.btn-cancel:hover {
    background: #ccc;
}
```

## Features to Add

### Database Integration

```python
from flask_sqlalchemy import SQLAlchemy

app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///library.db'
db = SQLAlchemy(app)

class Book(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(100), nullable=False)
    author = db.Column(db.String(100), nullable=False)
    rating = db.Column(db.Float)
```

### Edit Books

```python
@app.route('/edit/<int:id>', methods=['GET', 'POST'])
def edit(id):
    book = Book.query.get_or_404(id)
    if request.method == 'POST':
        book.title = request.form['title']
        book.author = request.form['author']
        book.rating = request.form['rating']
        db.session.commit()
        return redirect(url_for('home'))
    return render_template('edit.html', book=book)
```

### Search Function

```python
@app.route('/search')
def search():
    query = request.args.get('q')
    results = [b for b in all_books 
               if query.lower() in b['title'].lower() 
               or query.lower() in b['author'].lower()]
    return render_template('index.html', books=results)
```

### Sort Books

```python
@app.route('/')
def home():
    sort_by = request.args.get('sort', 'title')
    if sort_by == 'rating':
        books = sorted(all_books, key=lambda x: x['rating'], reverse=True)
    else:
        books = sorted(all_books, key=lambda x: x['title'])
    return render_template('index.html', books=books)
```

### Categories/Tags

```python
class Book:
    def __init__(self, title, author, rating, category):
        self.title = title
        self.author = author
        self.rating = rating
        self.category = category
```

## Form Validation

```python
@app.route("/add", methods=["GET", "POST"])
def add():
    if request.method == "POST":
        if not request.form.get('title') or not request.form.get('author'):
            return render_template('add.html', error="All fields required"), 400
        
        try:
            rating = float(request.form['rating'])
            if rating < 1 or rating > 10:
                raise ValueError
        except ValueError:
            return render_template('add.html', error="Rating must be 1-10"), 400
        
        # ... rest of code
```

## Export/Import

```python
import json

@app.route('/export')
def export():
    return jsonify(all_books)

@app.route('/import', methods=['POST'])
def import_books():
    data = request.get_json()
    all_books.extend(data)
    return redirect(url_for('home'))
```

## Statistics

```python
@app.route('/stats')
def stats():
    return {
        'total_books': len(all_books),
        'average_rating': sum(b['rating'] for b in all_books) / len(all_books) if all_books else 0,
        'highest_rated': max(all_books, key=lambda x: x['rating']) if all_books else None,
    }
```

## Local Storage

Using browser's localStorage:

```html
<script>
const books = JSON.parse(localStorage.getItem('books')) || [];
// Manage books in browser
</script>
```

## Responsive Design

```css
@media (max-width: 768px) {
    .container {
        padding: 1rem;
    }
    
    .books-table {
        font-size: 14px;
    }
    
    .btn-delete {
        padding: 3px 8px;
        font-size: 11px;
    }
}
```

## Accessibility

```html
<table role="grid" aria-label="Books in library">
    <thead>
        <tr>
            <th scope="col">Title</th>
            <th scope="col">Author</th>
            <th scope="col">Rating</th>
            <th scope="col">Action</th>
        </tr>
    </thead>
</table>
```

## Deployment

```bash
# Using Heroku
heroku create library-app
git push heroku main
```

## Resources

- Flask: <https://flask.palletsprojects.com/>
- SQLAlchemy: <https://www.sqlalchemy.org/>
- Bootstrap: <https://getbootstrap.com/>

## Book Rating Ideas

- ⭐⭐⭐⭐⭐ - Masterpiece
- ⭐⭐⭐⭐ - Great read
- ⭐⭐⭐ - Good
- ⭐⭐ - Decent
- ⭐ - Disappointing

Organize your reading journey! 📚
