# Neurosurgery-clinic-
Neurological surgery clinic 
neuro-clinic-pro/
├── backend/                     # Django backend
│   ├── patients/
│   │   ├── models.py           # نماذج قاعدة البيانات
│   │   ├── views.py            # المنطق البرمجي
│   │   ├── serializers.py      # تسلسل البيانات لـ API
│   │   └── urls.py             # مسارات التطبيق
│   ├── radiology/              # تطبيق الصور الشعاعية
│   │   ├── models.py
│   │   ├── dicom_viewer.py     # عارض DICOM مخصص
│   │   └── ai_analysis.py      # تحليل الذكاء الاصطناعي
│   ├── clinic/                 # إعدادات المشروع
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── asgi.py
│   ├── requirements.txt        # تبعيات Python
│   └── manage.py
├── frontend/                    # React frontend
│   ├── src/
│   │   ├── components/         # مكونات React
│   │   ├── pages/             # صفحات التطبيق
│   │   ├── services/          # اتصالات API
│   │   └── utils/             # أدوات مساعدة
│   ├── public/
│   └── package.json
├── docs/                       # التوثيق
│   ├── api.md                 # توثيق API
│   └── deployment.md          # دليل النشر
├── .github/                   # إعدادات GitHub
│   ├── workflows/            # GitHub Actions
│   │   └── ci-cd.yml        # أتمتة النشر
│   └── ISSUE_TEMPLATE/       # قوالب المشاكل
├── docker-compose.yml         # تكوين Docker
├── Dockerfile
└── README.md                  # وصف المشروع [citation:4][citation:9]

from django.db import models
from django.contrib.auth.models import User

class Patient(models.Model):
    GENDER_CHOICES = [('M', 'Male'), ('F', 'Female')]
    
    # المعلومات الأساسية
    first_name = models.CharField(max_length=100)
    last_name = models.CharField(max_length=100)
    age = models.PositiveIntegerField()
    gender = models.CharField(max_length=1, choices=GENDER_CHOICES)
    address = models.TextField()
    phone = models.CharField(max_length=20)
    occupation = models.CharField(max_length=100)
    registration_date = models.DateTimeField(auto_now_add=True)
    
    # السوابق الطبية
    medical_history = models.TextField(blank=True)
    surgical_history = models.TextField(blank=True)
    current_medications = models.TextField(blank=True)
    allergies = models.TextField(blank=True)
    
    # التفاصيل السريرية
    chief_complaint = models.TextField()
    clinical_exam = models.TextField()
    proposed_treatment = models.TextField(blank=True)
    
    # تتبع العلاج
    treatment_outcome = models.TextField(blank=True)
    follow_up_notes = models.TextField(blank=True)
    
    def __str__(self):
        return f"{self.first_name} {self.last_name}"

class RadiologicalStudy(models.Model):
    STUDY_TYPES = [
        ('MRI', 'Magnetic Resonance Imaging'),
        ('CT', 'Computed Tomography'),
        ('XRAY', 'X-Ray'),
    ]
    
    patient = models.ForeignKey(Patient, on_delete=models.CASCADE, related_name='radiological_studies')
    study_type = models.CharField(max_length=5, choices=STUDY_TYPES)
    study_date = models.DateTimeField()
    findings = models.TextField()
    image_file = models.FileField(upload_to='radiology/')
    notes = models.TextField(blank=True)
    
    # دعم معيار DICOM
    dicom_metadata = models.JSONField(blank=True, null=True)
    
    def __str__(self):
        return f"{self.patient} - {self.study_type} - {self.study_date}"

class LaboratoryResult(models.Model):
    patient = models.ForeignKey(Patient, on_delete=models.CASCADE, related_name='lab_results')
    test_name = models.CharField(max_length=200)
    test_date = models.DateTimeField()
    result_value = models.CharField(max_length=100)
    normal_range = models.CharField(max_length=100)
    units = models.CharField(max_length=50)
    notes = models.TextField(blank=True)
    
    def __str__(self):
        return f"{self.patient} - {self.test_name}"
        from rest_framework import viewsets, permissions
from rest_framework.decorators import action
from rest_framework.response import Response
from .models import Patient, RadiologicalStudy, LaboratoryResult
from .serializers import PatientSerializer, RadiologicalStudySerializer, LaboratoryResultSerializer
from .ai_analysis import analyze_mri

class PatientViewSet(viewsets.ModelViewSet):
    queryset = Patient.objects.all().order_by('-registration_date')
    serializer_class = PatientSerializer
    permission_classes = [permissions.IsAuthenticated]
    
    @action(detail=True, methods=['get'])
    def medical_history(self, request, pk=None):
        patient = self.get_object()
        return Response({
            'medical_history': patient.medical_history,
            'surgical_history': patient.surgical_history,
            'allergies': patient.allergies
        })
    
    @action(detail=True, methods=['post'])
    def upload_mri(self, request, pk=None):
        patient = self.get_object()
        image_file = request.FILES.get('image')
        
        # حفظ الصورة
        study = RadiologicalStudy.objects.create(
            patient=patient,
            study_type='MRI',
            image_file=image_file,
            study_date=timezone.now()
        )
        
        # تحليل الذكاء الاصطناعي
        analysis_result = analyze_mri(image_file)
        study.findings = analysis_result.get('findings', '')
        study.dicom_metadata = analysis_result.get('metadata', {})
        study.save()
        
        return Response({'status': 'MRI uploaded and analyzed', 'result': analysis_result})

class RadiologicalStudyViewSet(viewsets.ModelViewSet):
    queryset = RadiologicalStudy.objects.all()
    serializer_class = RadiologicalStudySerializer
    permission_classes = [permissions.IsAuthenticated]

class LaboratoryResultViewSet(viewsets.ModelViewSet):
    queryset = LaboratoryResult.objects.all()
    serializer_class = LaboratoryResultSerializer
    permission_classes = [permissions.IsAuthenticated]
    import os
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent

SECRET_KEY = 'your-secret-key-here'  # تغيير هذا في الإنتاج

DEBUG = True

ALLOWED_HOSTS = []

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'corsheaders',
    'patients',
    'radiology',
]

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'clinic.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'neuro_clinic',
        'USER': 'postgres',
        'PASSWORD': 'password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}

REST_FRAMEWORK = {
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.SessionAuthentication',
        'rest_framework.authentication.TokenAuthentication',
    ],
}

CORS_ALLOWED_ORIGINS = [
    "http://localhost:3000",  # React development server
]

MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
import React, { useState, useEffect } from 'react';
import { useParams } from 'react-router-dom';
import { getPatient, uploadMRI } from '../services/api';

const PatientDetail = () => {
    const { id } = useParams();
    const [patient, setPatient] = useState(null);
    const [selectedFile, setSelectedFile] = useState(null);
    const [analysisResult, setAnalysisResult] = useState(null);

    useEffect(() => {
        fetchPatient();
    }, [id]);

    const fetchPatient = async () => {
        try {
            const response = await getPatient(id);
            setPatient(response.data);
        } catch (error) {
            console.error('Error fetching patient:', error);
        }
    };

    const handleFileUpload = async (event) => {
        event.preventDefault();
        if (!selectedFile) return;

        const formData = new FormData();
        formData.append('image', selectedFile);

        try {
            const response = await uploadMRI(id, formData);
            setAnalysisResult(response.data.result);
            alert('تم تحميل الصورة وتحليلها بنجاح!');
        } catch (error) {
            console.error('Error uploading MRI:', error);
            alert('فشل في تحميل الصورة');
        }
    };

    if (!patient) return <div>جاري التحميل...</div>;

    return (
        <div className="patient-detail">
            <h2>معلومات المريض: {patient.first_name} {patient.last_name}</h2>
            
            <div className="patient-info">
                <p><strong>العمر:</strong> {patient.age}</p>
                <p><strong>الجنس:</strong> {patient.gender === 'M' ? 'ذكر' : 'أنثى'}</p>
                <p><strong>المهنة:</strong> {patient.occupation}</p>
                <p><strong>الهاتف:</strong> {patient.phone}</p>
                <p><strong>العنوان:</strong> {patient.address}</p>
            </div>

            <div className="medical-section">
                <h3>السوابق المرضية</h3>
                <textarea readOnly value={patient.medical_history} />
            </div>

            <div className="upload-section">
                <h3>رفع صورة MRI</h3>
                <form onSubmit={handleFileUpload}>
                    <input 
                        type="file" 
                        accept=".dcm,.dicom"
                        onChange={(e) => setSelectedFile(e.target.files[0])}
                    />
                    <button type="submit">رفع وتحليل</button>
                </form>
                
                {analysisResult && (
                    <div className="analysis-result">
                        <h4>نتائج التحليل:</h4>
                        <pre>{JSON.stringify(analysisResult, null, 2)}</pre>
                    </div>
                )}
            </div>
        </div>
    );
};

export default PatientDetail;
import axios from 'axios';

const API_BASE_URL = process.env.REACT_APP_API_URL || 'http://localhost:8000/api';

const api = axios.create({
    baseURL: API_BASE_URL,
    withCredentials: true,
});

// اعتراض الطلبات لإضافة token المصادقة
api.interceptors.request.use((config) => {
    const token = localStorage.getItem('authToken');
    if (token) {
        config.headers.Authorization = `Token ${token}`;
    }
    return config;
});

export const getPatients = () => api.get('/patients/');
export const getPatient = (id) => api.get(`/patients/${id}/`);
export const createPatient = (data) => api.post('/patients/', data);
export const uploadMRI = (patientId, formData) => 
    api.post(`/patients/${patientId}/upload_mri/`, formData, {
        headers: { 'Content-Type': 'multipart/form-data' }
    });

export default api;
# Backend Dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY backend/requirements.txt .
RUN pip install -r requirements.txt

COPY backend/ .

EXPOSE 8000

CMD ["gunicorn", "clinic.wsgi:application", "--bind", "0.0.0.0:8000"]
# Frontend Dockerfile
FROM node:16-alpine as build

WORKDIR /app

COPY frontend/package.json frontend/package-lock.json ./
RUN npm ci

COPY frontend/ .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
COPY frontend/nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test-backend:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend
        
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.10'
        
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        
    - name: Run tests
      run: |
        python manage.py test
      
  deploy-production:
    runs-on: ubuntu-latest
    needs: test-backend
    if: github.ref == 'refs/heads/main'
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Deploy to production
      uses: azure/webapps-deploy@v2
      with:
        app-name: 'neuro-clinic-pro'
        publish-profile: ${{ secrets.AZURE_PUBLISH_PROFILE }}
        git init
git add .
git commit -m "Initial commit for Neuro Clinic Pro"
git branch -M main
git remote add origin https://github.com/your-username/neuro-clinic-pro.git
git push -u origin main
# إنشاء بيئة افتراضية
python -m venv venv
source venv/bin/activate  # Linux/Mac
# أو
venv\Scripts\activate     # Windows

# تثبيت dependencies
pip install -r backend/requirements.txt

# إعداد قاعدة البيانات
python backend/manage.py migrate
python backend/manage.py createsuperuser

# تشغيل الخادم
python backend/manage.py runserver
cd frontend
npm install
npm start
from cryptography.fernet import Fernet

# توليد مفتاح تشفير (يخزن في متغيرات البيئة)
key = Fernet.generate_key()
cipher_suite = Fernet(key)

# تشفير البيانات
encrypted_data = cipher_suite.encrypt(b"Sensitive medical data")

# فك التشفير
decrypted_data = cipher_suite.decrypt(encrypted_data)
# في views.py
from rest_framework import permissions

class IsOwnerOrDoctor(permissions.BasePermission):
    def has_object_permission(self, request, view, obj):
        # يسمح للأطباء فقط بالوصول
        if request.user.groups.filter(name='Doctors').exists():
            return True
        return False
        # backend/radiology/ai_analysis.py
import pydicom
import numpy as np
import torch
from monai.networks.nets import UNet

class TumorSegmenter:
    def __init__(self, model_path):
        self.model = UNet(
            spatial_dims=3,
            in_channels=1,
            out_channels=2,
            channels=(16, 32, 64, 128, 256),
            strides=(2, 2, 2, 2)
        )
        self.model.load_state_dict(torch.load(model_path))
        self.model.eval()
    
    def analyze_mri(self, dicom_path):
        # قراءة ملف DICOM
        dicom = pydicom.dcmread(dicom_path)
        image_data = dicom.pixel_array.astype(np.float32)
        
        # معالجة الصورة
        processed_image = self.preprocess(image_data)
        
        # تحليل الورم
        with torch.no_grad():
            input_tensor = torch.from_numpy(processed_image).unsqueeze(0).unsqueeze(0)
            output = self.model(input_tensor)
            segmentation = torch.argmax(output, dim=1).squeeze().numpy()
        
        return {
            'findings': self.generate_findings(segmentation, dicom),
            'metadata': self.extract_metadata(dicom),
            'tumor_volume': np.sum(segmentation) * float(dicom.PixelSpacing[0])**3
        }
    
    def preprocess(self, image):
        # تطبيع الصورة
        image = (image - np.min(image)) / (np.max(image) - np.min(image))
        return image
    
    def generate_findings(self, segmentation, dicom):
        volume = np.sum(segmentation) * float(dicom.PixelSpacing[0])**3
        return f"تم اكتشاف ورم بحجم {volume:.2f} ملم³ في الفص الجبهي"
    
    def extract_metadata(self, dicom):
        return {
            'patient_name': str(dicom.PatientName),
            'study_date': str(dicom.StudyDate),
            'modality': str(dicom.Modality),
            'slice_thickness': str(dicom.SliceThickness)
        }
        *.pyc
__pycache__
.env
db.sqlite3
media/
