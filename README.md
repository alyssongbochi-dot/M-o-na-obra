# file: requirements.txt
fastapi
uvicorn
sqlalchemy
alembic
python-jose[cryptography]
passlib[bcrypt]
python-multipart
pydantic-settings

# file: src/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    DATABASE_URL: str = "sqlite:///./app.db"
    SECRET_KEY: str = "supersecret"
    ALGORITHM: str = "HS256"

settings = Settings()

# file: src/database.py
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
from .config import settings

engine = create_engine(settings.DATABASE_URL, connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

# file: src/models.py
from sqlalchemy import Column, Integer, String, ForeignKey
from .database import Base

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True, index=True)
    email = Column(String, unique=True, index=True)
    hashed_password = Column(String)

class Professional(Base):
    __tablename__ = "professionals"
    id = Column(Integer, primary_key=True, index=True)
    user_id = Column(Integer, ForeignKey("users.id"))
    bio = Column(String)

# file: src/main.py
from fastapi import FastAPI
from .database import engine, Base

Base.metadata.create_all(bind=engine)
app = FastAPI(title="LinkedInCloneAPI")

@app.get("/")
def read_root():
    return {"message": "Welcome to the Job API"}

# file: .gitignore
__pycache__/
*.pyc
.env
app.db
alembic/versions/*.py
.pytest_cache/
.venv/

# file: README.md
# LinkedIn Clone API
Professional networking API built with FastAPI.

## Setup
1. pip install -r requirements.txt
2. alembic init alembic
3. uvicorn src.main:app --reload

# file: .github/workflows/main.yml
name: CI
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Set up Python
        uses: actions/setup-python@v2
        with: {python-version: '3.9'}
      - run: pip install -r requirements.txt
      - run: pytest
