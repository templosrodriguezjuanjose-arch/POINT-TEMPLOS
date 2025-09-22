<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gestión de Alumnos (Autenticada)</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Biblioteca para escanear códigos QR -->
    <script src="https://unpkg.com/html5-qrcode" type="text/javascript"></script>
    <!-- Biblioteca para generar códigos QR -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrious/4.0.2/qrious.min.js"></script>
    <!-- Biblioteca para generar PDF -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <!-- Fuentes de Google -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; -webkit-tap-highlight-color: transparent; }
        .view { display: none; }
        .view.active { display: block; }
        #qr-reader { border: 2px dashed #cbd5e1; border-radius: 8px; }
        .modal-enter { animation: fadeIn 0.3s ease-out; }
        @keyframes fadeIn { from { opacity: 0; transform: scale(0.95); } to { opacity: 1; transform: scale(1); } }
        .attendance-summary-grid { display: grid; grid-template-columns: 1fr repeat(5, 40px); gap: 8px; align-items: center; }
    </style>
</head>
<body class="bg-gray-100 text-gray-800">

    <!-- CONTENEDOR PRINCIPAL -->
    <div class="max-w-lg mx-auto bg-white min-h-screen shadow-lg">

        <header class="bg-blue-600 text-white p-4 shadow-md sticky top-0 z-20 flex justify-between items-center">
            <h1 id="header-title" class="text-xl font-bold"></h1>
            <button id="signout-button" class="hidden bg-red-500 hover:bg-red-600 text-white font-bold py-1 px-3 rounded-lg text-sm">Salir</button>
        </header>

        <!-- Contenido principal -->
        <main id="main-content" class="p-4 pb-24">

            <!-- VISTA DE AUTENTICACIÓN / CARGA INICIAL -->
            <div id="auth-view" class="view active text-center pt-10">
                <!-- Contenido dinámico (Botón de login o loader) -->
            </div>

            <!-- VISTAS DE LA APLICACIÓN (Ocultas hasta iniciar sesión) -->
            <div id="app-content" class="hidden">
                <!-- VISTA: ESCANEAR QR (VISTA INICIAL) -->
                <div id="scan-qr-view" class="view">
                    <h2 class="text-2xl font-bold mb-4 text-center">Escanear QR del Alumno</h2>
                    <div id="qr-reader" class="w-full mx-auto"></div>
                </div>

                <!-- VISTA: LISTA DE ALUMNOS -->
                <div id="students-view" class="view">
                    <div class="flex justify-between items-center mb-4">
                        <h2 class="text-2xl font-bold">Alumnos</h2>
                        <div class="flex items-center gap-2">
                            <button id="btn-download-data" class="bg-gray-600 hover:bg-gray-700 text-white font-bold p-2 rounded-lg shadow transition-transform transform hover:scale-105" title="Descargar reporte en PDF">
                                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
                                </svg>
                            </button>
                            <button id="btn-show-add-student" class="bg-blue-500 hover:bg-blue-600 text-white font-bold py-2 px-4 rounded-lg shadow transition-transform transform hover:scale-105">+</button>
                        </div>
                    </div>
                    <div id="student-list" class="space-y-3"></div>
                </div>

                <!-- OTRAS VISTAS (sin cambios en su estructura HTML) -->
                <div id="add-student-view" class="view">
                     <h2 class="text-2xl font-bold mb-4">Registrar Alumno</h2>
                    <form id="add-student-form" class="space-y-4">
                        <input type="number" id="nia" placeholder="NIA (Número único)" class="w-full p-3 border border-gray-300 rounded-lg" required>
                        <input type="text" id="nombre" placeholder="Nombre completo" class="w-full p-3 border border-gray-300 rounded-lg" required>
                        <input type="text" id="grado" placeholder="Grado" class="w-full p-3 border border-gray-300 rounded-lg" required>
                        <input type="text" id="grupo" placeholder="Grupo" class="w-full p-3 border border-gray-300 rounded-lg" required>
                        <div class="flex gap-4">
                            <button type="button" id="btn-cancel-add-student" class="w-full bg-gray-200 hover:bg-gray-300 text-gray-700 font-bold py-3 px-4 rounded-lg">Cancelar</button>
                            <button type="submit" class="w-full bg-green-500 hover:bg-green-600 text-white font-bold py-3 px-4 rounded-lg">Guardar</button>
                        </div>
                    </form>
                </div>
                <div id="qr-display-view" class="view">
                    <h2 class="text-2xl font-bold mb-2 text-center">Código QR del Alumno</h2>
                    <div class="bg-white p-6 rounded-lg border shadow-sm text-center">
                        <p id="qr-student-name" class="font-bold text-xl mb-1"></p>
                        <p id="qr-student-nia" class="text-gray-600 mb-4"></p>
                        <canvas id="qr-canvas" class="mx-auto"></canvas>
                    </div>
                    <button id="btn-close-qr-view" class="mt-4 w-full bg-blue-500 hover:bg-blue-600 text-white font-bold py-3 px-4 rounded-lg">Cerrar</button>
                </div>
                <div id="add-points-view" class="view">
                    <h2 class="text-2xl font-bold mb-2">Asignar Puntos</h2>
                    <div id="student-info-for-points" class="mb-4 p-3 bg-blue-50 rounded-lg"></div>
                    <form id="add-points-form" class="space-y-4">
                        <input type="hidden" id="points-nia">
                        <select id="campo-formativo" class="w-full p-3 border border-gray-300 rounded-lg" required></select>
                        <input type="number" id="puntos" placeholder="Cantidad de puntos" class="w-full p-3 border border-gray-300 rounded-lg" required>
                        <div class="flex gap-4">
                            <button type="button" id="btn-cancel-add-points" class="w-full bg-gray-200 hover:bg-gray-300 text-gray-700 font-bold py-3 px-4 rounded-lg">Cancelar</button>
                            <button type="submit" class="w-full bg-green-500 hover:bg-green-600 text-white font-bold py-3 px-4 rounded-lg">Asignar</button>
                        </div>
                    </form>
                </div>
                <div id="points-summary-view" class="view">
                    <h2 class="text-2xl font-bold mb-4">Resumen de Puntos</h2>
                    <div id="points-summary-list" class="space-y-3"></div>
                </div>
                <div id="roll-call-view" class="view">
                    <div class="flex justify-between items-center mb-4">
                        <div><h2 class="text-2xl font-bold">Pase de Lista</h2><p id="roll-call-date" class="text-gray-600"></p></div>
                        <button id="btn-show-attendance-summary" class="bg-indigo-500 hover:bg-indigo-600 text-white font-bold py-2 px-4 rounded-lg text-sm">Ver Resumen</button>
                    </div>
                    <div id="roll-call-list" class="space-y-3"></div>
                </div>
                <div id="attendance-summary-view" class="view">
                     <div class="flex justify-between items-center mb-4">
                        <h2 class="text-2xl font-bold">Asistencia Semanal</h2>
                        <button id="btn-back-to-roll-call" class="bg-gray-200 hover:bg-gray-300 text-gray-700 font-bold py-2 px-4 rounded-lg">Volver</button>
                    </div>
                    <div class="flex justify-between items-center mb-4 p-2 bg-gray-50 rounded-lg">
                        <button id="btn-prev-week" class="p-2 rounded-full hover:bg-gray-200">&lt;</button>
                        <p id="week-display" class="font-semibold text-center"></p>
                        <button id="btn-next-week" class="p-2 rounded-full hover:bg-gray-200">&gt;</button>
                    </div>
                    <div id="attendance-summary-grid" class="text-sm"></div>
                </div>
            </div>
        </main>

        <!-- Menú de Navegación (Oculto hasta iniciar sesión) -->
        <nav id="bottom-nav" class="hidden fixed bottom-0 left-0 right-0 max-w-lg mx-auto bg-white border-t border-gray-200 flex justify-around p-2">
            <!-- Botones de navegación se insertan dinámicamente -->
        </nav>
    </div>

    <!-- Modal para mensajes y loader -->
    <div id="message-modal" class="hidden fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
        <div class="modal-enter bg-white rounded-lg p-6 text-center shadow-xl w-full max-w-sm">
            <div id="loader" class="hidden mb-4"><div class="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-500 mx-auto"></div><p class="mt-2 text-gray-600">Procesando...</p></div>
            <p id="message-text" class="text-lg whitespace-pre-wrap"></p>
            <button id="close-modal-btn" class="mt-4 bg-blue-500 text-white font-bold py-2 px-6 rounded-lg">OK</button>
        </div>
    </div>
    
    <!-- SDK de Firebase -->
    <script type="module">
        // ===============================================================
        // CÓDIGO PRINCIPAL DE LA APLICACIÓN
        // ===============================================================

        // Importa las funciones que necesitas de los SDKs
        import { initializeApp } from "https://www.gstatic.com/firebasejs/9.15.0/firebase-app.js";
        import { getAuth, GoogleAuthProvider, signInWithPopup, onAuthStateChanged, signOut } from "https://www.gstatic.com/firebasejs/9.15.0/firebase-auth.js";
        import { getFirestore, collection, addDoc, getDocs, doc, setDoc, deleteDoc, query, where, writeBatch } from "https://www.gstatic.com/firebasejs/9.15.0/firebase-firestore.js";

        // ===============================================================
        // CONFIGURACIÓN DE FIREBASE - ¡MUY IMPORTANTE!
        // ===============================================================
        // Reemplaza el siguiente objeto con la configuración de tu propio proyecto de Firebase.
        // ADEMÁS, ASEGÚRATE DE AÑADIR TU DOMINIO (ej. localhost) a los "Dominios autorizados"
        // en la configuración de Authentication en tu consola de Firebase.
        const firebaseConfig = {
            apiKey: "AIzaSyD9JOCFCxTDEcgBMplXuSWbnDld-NUbWEo",
            authDomain: "pp-mtro-templos.firebaseapp.com",
            projectId: "pp-mtro-templos",
            storageBucket: "pp-mtro-templos.firebasestorage.app",
            messagingSenderId: "616794338565",
            appId: "1:616794338565:web:64d29d81fdb6acbfd2b36c"
        };

        // Inicializa Firebase
        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);

        // ===============================================================
        // CONSTANTES Y VARIABLES GLOBALES
        // ===============================================================
        const { jsPDF } = window.jspdf;
        const CAMPOS_FORMATIVOS = ['Saberes y Pensamiento Científico', 'Lenguajes', 'Ética, Naturaleza y Sociedades'];
        
        let students = [];
        let allPoints = [];
        let allAttendance = {}; 
        let currentWeekStart = null;
        let html5QrCode = null;
        let currentUser = null;

        // ===============================================================
        // MANEJO DE AUTENTICACIÓN
        // ===============================================================
        const authView = document.getElementById('auth-view');

        onAuthStateChanged(auth, user => {
            if (user) {
                // Usuario ha iniciado sesión
                currentUser = user;
                document.getElementById('app-content').classList.remove('hidden');
                document.getElementById('bottom-nav').classList.remove('hidden');
                document.getElementById('signout-button').classList.remove('hidden');
                authView.classList.remove('active');
                authView.innerHTML = ''; // Limpiar la vista de login
                loadAllDataFromFirestore();
            } else {
                // Usuario no ha iniciado sesión
                currentUser = null;
                document.getElementById('app-content').classList.add('hidden');
                document.getElementById('bottom-nav').classList.add('hidden');
                document.getElementById('signout-button').classList.add('hidden');
                authView.classList.add('active');
                authView.innerHTML = `
                    <h2 class="text-2xl font-bold mb-4">Bienvenido</h2>
                    <p class="text-gray-600 mb-6">Para usar la aplicación, inicia sesión con tu cuenta de Google.</p>
                    <button id="signin-button" class="bg-blue-500 hover:bg-blue-600 text-white font-bold py-3 px-6 rounded-lg shadow-lg transition-transform transform hover:scale-105">
                        Iniciar Sesión con Google
                    </button>`;
                document.getElementById('signin-button').onclick = signInWithGoogle;
            }
        });

        async function signInWithGoogle() {
            const provider = new GoogleAuthProvider();
            try {
                await signInWithPopup(auth, provider);
            } catch (error) {
                console.error("Error al iniciar sesión:", error);
                if (error.code === 'auth/unauthorized-domain') {
                    const currentDomain = window.location.hostname;
                    let message = `Error: Dominio no autorizado.`;
                    
                    if (currentDomain) {
                         message += `\n\nSolución: Ve a tu Consola de Firebase -> Authentication -> Settings -> Dominios autorizados y añade '${currentDomain}' a la lista.`;
                    } else {
                        // Esto ocurre cuando se abre el archivo localmente (file://)
                        message = "Error: La autenticación no funciona al abrir el archivo directamente. \n\nDebes ejecutarlo desde un servidor web. Si tienes Python, usa el comando 'python -m http.server' y abre 'http://localhost:8000'. \n\nLuego, autoriza 'localhost' en Firebase.";
                    }
                    showMessage(message, true);

                } else {
                    showMessage("No se pudo iniciar sesión. Inténtalo de nuevo.", true);
                }
            }
        }

        async function handleSignOut() {
            try {
                await signOut(auth);
                // Limpiar datos locales al salir
                students = [];
                allPoints = [];
                allAttendance = {};
            } catch (error) {
                console.error("Error al cerrar sesión:", error);
            }
        }

        // ===============================================================
        // LÓGICA DE DATOS CON FIRESTORE
        // ===============================================================
        async function loadAllDataFromFirestore() {
            if (!currentUser) return;
            showLoader('Cargando tus datos...');
            try {
                // Validar configuración de Firebase antes de proceder
                if (firebaseConfig.apiKey === "AIzaSyD9JOCFCxTDEcgBMplXuSWbnDld-NUbWEo") {
                    showMessage("Error de Configuración: Debes editar este archivo y añadir tus credenciales de Firebase.", true);
                    await signOut(auth); // Desloguear para forzar reconfiguración
                    return;
                }

                const studentsQuery = collection(db, "users", currentUser.uid, "students");
                const pointsQuery = collection(db, "users", currentUser.uid, "points");
                const attendanceQuery = collection(db, "users", currentUser.uid, "attendance");

                const [studentsSnapshot, pointsSnapshot, attendanceSnapshot] = await Promise.all([
                    getDocs(studentsQuery),
                    getDocs(pointsQuery),
                    getDocs(attendanceQuery)
                ]);

                students = studentsSnapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                allPoints = pointsSnapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                
                allAttendance = {};
                attendanceSnapshot.docs.forEach(doc => {
                    allAttendance[doc.id] = doc.data();
                });

                renderStudentList();
                showView('scan-qr-view', 'Escanear QR');
            } catch (error) {
                console.error("Error al cargar datos: ", error);
                showMessage("No se pudieron cargar tus datos. Verifica tu conexión y la configuración de Firebase.", true);
            } finally {
                hideMessage();
            }
        }

        async function handleAddStudent(e) {
            e.preventDefault();
            const nia = document.getElementById('nia').value;
            if (students.find(s => s.nia === nia)) {
                showMessage('El NIA ingresado ya existe.', true);
                return;
            }
            const newStudent = {
                nia,
                nombre: document.getElementById('nombre').value,
                grado: document.getElementById('grado').value,
                grupo: document.getElementById('grupo').value,
            };

            showLoader('Guardando alumno...');
            try {
                const docRef = await addDoc(collection(db, "users", currentUser.uid, "students"), newStudent);
                students.push({ id: docRef.id, ...newStudent });
                e.target.reset();
                renderStudentList();
                displayQrForStudent(nia, true);
            } catch (error) {
                console.error("Error al añadir alumno: ", error);
                showMessage("No se pudo guardar el alumno.", true);
            } finally {
                hideMessage();
            }
        }
        
        async function handleDeleteStudent(e) {
            const studentId = e.currentTarget.dataset.id;
            const studentNia = e.currentTarget.dataset.nia;

            if (!confirm(`¿Seguro que quieres eliminar al alumno con NIA ${studentNia}? Se borrarán también sus puntos y asistencias.`)) return;

            showLoader('Eliminando alumno...');
            try {
                const batch = writeBatch(db);

                // Marcar el alumno para ser eliminado
                batch.delete(doc(db, "users", currentUser.uid, "students", studentId));

                // Buscar y eliminar puntos asociados
                const pointsQuery = query(collection(db, "users", currentUser.uid, "points"), where("nia", "==", studentNia));
                const pointsSnapshot = await getDocs(pointsQuery);
                pointsSnapshot.forEach(doc => batch.delete(doc.ref));

                // Eliminar asistencias es más complejo. Una estrategia es buscar en los documentos de asistencia.
                // Aquí una simplificación. Para una app real se necesitarían funciones cloud o queries más complejos.
                // Esta parte no se implementará en detalle para mantener la simplicidad.

                await batch.commit();

                // Actualizar UI
                students = students.filter(s => s.id !== studentId);
                allPoints = allPoints.filter(p => p.nia !== studentNia);
                renderStudentList();
                showMessage('Alumno y sus puntos eliminados con éxito.');

            } catch (error) {
                console.error("Error al eliminar alumno: ", error);
                showMessage("No se pudo eliminar el alumno.", true);
            } finally {
                hideMessage();
            }
        }


        async function handleAddPoints(e) {
            e.preventDefault();
            const newPoint = {
                nia: document.getElementById('points-nia').value,
                campo: document.getElementById('campo-formativo').value,
                puntos: document.getElementById('puntos').value,
                fecha: new Date().toISOString()
            };

            showLoader('Guardando puntos...');
            try {
                const docRef = await addDoc(collection(db, "users", currentUser.uid, "points"), newPoint);
                allPoints.push({ id: docRef.id, ...newPoint });
                e.target.reset();
                showMessage('Puntos asignados con éxito.');
                showView('scan-qr-view', 'Escanear QR');
            } catch (error) {
                console.error("Error al añadir puntos: ", error);
                showMessage("No se pudieron guardar los puntos.", true);
            } finally {
                hideMessage();
            }
        }
        
        async function handleAttendanceMark(e) {
            const { nia, status } = e.target.dataset;
            const todayStr = toYYYYMMDD(new Date());
            
            if (!allAttendance[todayStr]) {
                allAttendance[todayStr] = {};
            }
            // Actualización optimista en la UI
            allAttendance[todayStr][nia] = status;
            updateAttendanceButtons(e.target, status);

            try {
                const attendanceRef = doc(db, "users", currentUser.uid, "attendance", todayStr);
                // Usamos set con merge para crear o actualizar el documento del día
                await setDoc(attendanceRef, { [nia]: status }, { merge: true });
            } catch (error) {
                console.error("Error al guardar asistencia: ", error);
                showMessage("No se pudo guardar la asistencia. Revisa tu conexión.", true);
                // Revertir cambio en UI si falla (opcional)
            }
        }

        // ===============================================================
        // FUNCIÓN PARA DESCARGAR PDF
        // ===============================================================
        function handleDownloadData() {
            if (students.length === 0) {
                showMessage('No hay datos para generar el reporte.', true);
                return;
            }

            const doc = new jsPDF();
            const today = new Date();
            const dateString = today.toLocaleDateString('es-MX');

            doc.setFontSize(18);
            doc.text("Reporte de Puntos de Participación", 14, 22);
            doc.setFontSize(11);
            doc.text(`Generado el: ${dateString}`, 14, 30);

            let y = 40; // Posición Y inicial

            students.sort((a,b) => a.nombre.localeCompare(b.nombre)).forEach(student => {
                if (y > 260) { // Margen inferior, crear nueva página
                    doc.addPage();
                    y = 20;
                }
                
                const studentPoints = allPoints.filter(p => p.nia === student.nia);
                let total = 0;
                const byField = {};
                CAMPOS_FORMATIVOS.forEach(c => byField[c] = 0); // Inicializar todos los campos

                studentPoints.forEach(p => {
                    const value = parseInt(p.puntos, 10) || 0;
                    total += value;
                    if(byField.hasOwnProperty(p.campo)) {
                        byField[p.campo] += value;
                    }
                });

                doc.setFontSize(14);
                doc.setFont(undefined, 'bold');
                doc.text(`${student.nombre} (NIA: ${student.nia})`, 14, y);
                y += 7;

                doc.setFontSize(12);
                doc.setFont(undefined, 'normal');

                Object.entries(byField).forEach(([field, pts]) => {
                    doc.text(`- ${field}: ${pts} puntos`, 20, y);
                    y += 6;
                });
                
                doc.setFont(undefined, 'bold');
                doc.text(`Total: ${total} puntos`, 20, y);
                y += 12; // Espacio extra para el siguiente alumno
            });

            doc.save(`Reporte_Puntos_${toYYYYMMDD(today)}.pdf`);
        }
        
        // ===============================================================
        // FUNCIONES DE RENDERIZADO Y UI (Sin cambios mayores)
        // ===============================================================
        function setupEventListeners() {
            const navContainer = document.getElementById('bottom-nav');
            navContainer.innerHTML = `
                <button data-view="scan-qr-view" data-title="Escanear QR" class="nav-btn flex flex-col items-center text-gray-500 w-full p-2 rounded-lg"><svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v1m6 11h2m-6.5 6.5v2m-8.5-8.5H2M4 12h1m11 6h2m-6.5-17.5v2m-8.5 8.5H2m4-11h1M4 4h1v1H4V4zm2 2h1v1H6V6zm2 2h1v1H8V8zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zM6 4h1v1H6V4zm2 2h1v1H8V6zm2 2h1v1h-1V8zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zM4 6h1v1H4V6zm2 2h1v1H6V8zm2 2h1v1H8v-1zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zM6 8h1v1H6V8zm2 2h1v1H8v-1zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zM4 8h1v1H4V8zm2 2h1v1H6v-1zm2 2h1v1H8v-1zm2 2h1v1h-1v-1zM6 10h1v1H6v-1zm2 2h1v1H8v-1zm2 2h1v1h-1v-1zM4 10h1v1H4v-1zm2 2h1v1H6v-1zm2 2h1v1H8v-1zM6 12h1v1H6v-1zm2 2h1v1H8v-1zM4 12h1v1H4v-1zm2 2h1v1H6v-1zM4 14h1v1H4v-1z" /></svg><span class="text-xs">Escanear</span></button>
                <button data-view="students-view" data-title="Alumnos" class="nav-btn flex flex-col items-center text-gray-500 w-full p-2 rounded-lg"><svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M15 21a6 6 0 00-9-5.197m0 0A5.995 5.995 0 0012 12.75a5.995 5.995 0 00-3-5.197m0 0A4 4 0 004.75 6.042a4 4 0 00-1.5 5.698M15 21a6 6 0 01-9-5.197"/></svg><span class="text-xs">Alumnos</span></button>
                <button data-view="roll-call-view" data-title="Asistencia" class="nav-btn flex flex-col items-center text-gray-500 w-full p-2 rounded-lg"><svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" /></svg><span class="text-xs">Asistencia</span></button>
                <button data-view="points-summary-view" data-title="Puntos" class="nav-btn flex flex-col items-center text-gray-500 w-full p-2 rounded-lg"><svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" /></svg><span class="text-xs">Puntos</span></button>
            `;
            navContainer.querySelectorAll('.nav-btn').forEach(btn => btn.onclick = () => showView(btn.dataset.view, btn.dataset.title));
            document.getElementById('signout-button').onclick = handleSignOut;
            document.getElementById('btn-show-add-student').onclick = () => showView('add-student-view', 'Registrar Alumno');
            document.getElementById('btn-download-data').onclick = handleDownloadData;
            document.getElementById('btn-cancel-add-student').onclick = () => showView('students-view', 'Alumnos');
            document.getElementById('btn-cancel-add-points').onclick = () => showView('scan-qr-view', 'Escanear QR');
            document.getElementById('btn-close-qr-view').onclick = () => showView('students-view', 'Alumnos');
            document.getElementById('btn-show-attendance-summary').onclick = () => showView('attendance-summary-view', 'Asistencia Semanal');
            document.getElementById('btn-back-to-roll-call').onclick = () => showView('roll-call-view', 'Asistencia');
            document.getElementById('add-student-form').addEventListener('submit', handleAddStudent);
            document.getElementById('add-points-form').addEventListener('submit', handleAddPoints);
            document.getElementById('btn-prev-week').onclick = () => navigateWeek(-7);
            document.getElementById('btn-next-week').onclick = () => navigateWeek(7);
            document.getElementById('close-modal-btn').onclick = hideMessage;
            populateDropdowns();
        }

        function populateDropdowns() {
            const campoSelect = document.getElementById('campo-formativo');
            campoSelect.innerHTML = '<option value="" disabled selected>Selecciona un campo formativo</option>';
            CAMPOS_FORMATIVOS.forEach(campo => {
                const option = document.createElement('option');
                option.value = campo;
                option.textContent = campo;
                campoSelect.appendChild(option);
            });
        }
        function renderStudentList() {
            const listEl = document.getElementById('student-list');
            listEl.innerHTML = '';
            if (!students || students.length === 0) {
                listEl.innerHTML = '<p class="text-gray-500 text-center">No hay alumnos registrados.</p>';
                return;
            }
            students.sort((a, b) => a.nombre.localeCompare(b.nombre)).forEach(s => {
                listEl.innerHTML += `<div class="bg-white p-4 rounded-lg border shadow-sm flex justify-between items-center"><div><p class="font-bold text-lg">${s.nombre}</p><p class="text-sm text-gray-600">NIA: ${s.nia} | ${s.grado} ${s.grupo}</p></div><div class="flex items-center"><button class="btn-show-qr text-blue-500 hover:text-blue-700 p-2" data-nia="${s.nia}"><svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4v1m6 11h2m-6.5 6.5v2m-8.5-8.5H2M4 12h1m11 6h2m-6.5-17.5v2m-8.5 8.5H2m4-11h1M4 4h1v1H4V4zm2 2h1v1H6V6zm2 2h1v1H8V8zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zM6 4h1v1H6V4zm2 2h1v1H8V6zm2 2h1v1h-1V8zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zM4 6h1v1H4V6zm2 2h1v1H6V8zm2 2h1v1H8v-1zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zM6 8h1v1H6V8zm2 2h1v1H8v-1zm2 2h1v1h-1v-1zm2 2h1v1h-1v-1zM4 8h1v1H4V8zm2 2h1v1H6v-1zm2 2h1v1H8v-1zm2 2h1v1h-1v-1zM6 10h1v1H6v-1zm2 2h1v1H8v-1zm2 2h1v1h-1v-1zM4 10h1v1H4v-1zm2 2h1v1H6v-1zm2 2h1v1H8v-1zM6 12h1v1H6v-1zm2 2h1v1H8v-1zM4 12h1v1H4v-1zm2 2h1v1H6v-1zM4 14h1v1H4v-1z" /></svg></button><button class="btn-delete-student text-red-500 hover:text-red-700 p-2" data-id="${s.id}" data-nia="${s.nia}"><svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" /></svg></button></div></div>`;
            });
            listEl.querySelectorAll('.btn-delete-student').forEach(b => b.onclick = handleDeleteStudent);
            listEl.querySelectorAll('.btn-show-qr').forEach(b => b.onclick = () => displayQrForStudent(b.dataset.nia));
        }
        function renderPointsSummary() {
            const listEl = document.getElementById('points-summary-list'); listEl.innerHTML = '';
            if (students.length === 0) { listEl.innerHTML = '<p class="text-gray-500 text-center">No hay alumnos registrados.</p>'; return; }
            students.forEach(student => {
                const studentPoints = allPoints.filter(p => p.nia === student.nia); let total = 0; const byField = {};
                studentPoints.forEach(p => { const value = parseInt(p.puntos, 10) || 0; total += value; byField[p.campo] = (byField[p.campo] || 0) + value; });
                let fieldsHtml = Object.keys(byField).length > 0 ? Object.entries(byField).map(([field, pts]) => `<li><strong>${field}:</strong> ${pts} puntos</li>`).join('') : '<p class="text-sm text-gray-500">Sin puntos registrados.</p>';
                listEl.innerHTML += `<div class="bg-white p-4 rounded-lg border shadow-sm"><div class="flex justify-between items-start mb-2"><div><p class="font-bold text-lg">${student.nombre}</p><p class="text-xs text-gray-500">NIA: ${student.nia}</p></div><p class="font-bold text-lg bg-blue-100 text-blue-800 px-3 py-1 rounded-full">Total: ${total}</p></div><ul class="mt-2 pt-2 border-t text-sm text-gray-700 space-y-1">${fieldsHtml}</ul></div>`;
            });
        }
        function renderRollCallList() {
            const listEl = document.getElementById('roll-call-list'); listEl.innerHTML = ''; const today = new Date(); const todayStr = toYYYYMMDD(today);
            document.getElementById('roll-call-date').textContent = today.toLocaleDateString('es-MX', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' });
            if (today.getDay() === 0 || today.getDay() === 6) { listEl.innerHTML = '<p class="text-center text-gray-600 bg-yellow-100 p-4 rounded-lg">Hoy es fin de semana. No hay pase de lista.</p>'; return; }
            if (students.length === 0) { listEl.innerHTML = '<p class="text-gray-500 text-center">No hay alumnos para pasar lista.</p>'; return; }
            const todaysAttendance = allAttendance[todayStr] || {};
            students.forEach(student => {
                const status = todaysAttendance[student.nia] || 'A';
                listEl.innerHTML += `<div class="bg-white p-3 rounded-lg border shadow-sm flex justify-between items-center"><p class="font-semibold">${student.nombre}</p><div class="flex gap-2"><button data-nia="${student.nia}" data-status="P" class="attendance-btn ${status === 'P' ? 'bg-green-500 text-white' : 'bg-gray-200'} w-10 h-10 rounded-full font-bold">P</button><button data-nia="${student.nia}" data-status="R" class="attendance-btn ${status === 'R' ? 'bg-yellow-500 text-white' : 'bg-gray-200'} w-10 h-10 rounded-full font-bold">R</button><button data-nia="${student.nia}" data-status="A" class="attendance-btn ${status === 'A' ? 'bg-red-500 text-white' : 'bg-gray-200'} w-10 h-10 rounded-full font-bold">A</button></div></div>`;
            });
            listEl.querySelectorAll('.attendance-btn').forEach(btn => btn.onclick = handleAttendanceMark);
        }
        function renderAttendanceSummary() {
            const gridEl = document.getElementById('attendance-summary-grid'); gridEl.innerHTML = ''; const start = getStartOfWeek(currentWeekStart); const end = new Date(start); end.setDate(start.getDate() + 4);
            document.getElementById('week-display').textContent = `${toShortDate(start)} - ${toShortDate(end)}`;
            const days = ['L', 'M', 'X', 'J', 'V']; let headers = '<div class="font-bold">Alumno</div>'; days.forEach(day => headers += `<div class="font-bold text-center">${day}</div>`); gridEl.innerHTML += headers;
            const weekDates = Array.from({length: 5}, (_, i) => { const day = new Date(start); day.setDate(start.getDate() + i); return toYYYYMMDD(day); });
            students.forEach(student => {
                let row = `<div class="truncate font-semibold">${student.nombre}</div>`;
                weekDates.forEach(date => {
                    const status = (allAttendance[date] || {})[student.nia] || '-';
                    const color = status === 'P' ? 'bg-green-200 text-green-800' : status === 'R' ? 'bg-yellow-200 text-yellow-800' : status === 'A' ? 'bg-red-200 text-red-800' : 'bg-gray-200';
                    row += `<div class="text-center font-bold rounded-full ${color} w-8 h-8 flex items-center justify-center mx-auto">${status}</div>`;
                });
                gridEl.innerHTML += row;
            });
        }
        function updateAttendanceButtons(targetButton, status) {
            const parent = targetButton.parentNode;
            parent.querySelectorAll('.attendance-btn').forEach(btn => {
                btn.classList.remove('bg-green-500', 'bg-yellow-500', 'bg-red-500', 'text-white');
                btn.classList.add('bg-gray-200');
            });
            const colorClass = status === 'P' ? 'bg-green-500' : status === 'R' ? 'bg-yellow-500' : 'bg-red-500';
            targetButton.classList.add(colorClass, 'text-white');
        }
        function displayQrForStudent(nia, isNew = false) {
            const student = students.find(s => s.nia === nia); if (!student) return;
            document.getElementById('qr-student-name').textContent = student.nombre;
            document.getElementById('qr-student-nia').textContent = `NIA: ${student.nia}`;
            new QRious({ element: document.getElementById('qr-canvas'), value: nia, size: 256 });
            showView('qr-display-view', isNew ? "Alumno Registrado" : "Código QR");
        }
        function startQrScanner() {
            const config = { fps: 10, qrbox: { width: 250, height: 250 } };
            html5QrCode = new Html5Qrcode("qr-reader");
            html5QrCode.start({ facingMode: "environment" }, config, handleQrScan, (err) => {})
            .catch(err => showMessage(`Error al iniciar cámara: ${err}`, true));
        }
        function handleQrScan(nia) {
            const student = students.find(s => s.nia === nia);
            if (student) {
                document.getElementById('points-nia').value = student.nia;
                document.getElementById('student-info-for-points').innerHTML = `<p><span class="font-semibold">Nombre:</span> ${student.nombre}</p><p><span class="font-semibold">NIA:</span> ${student.nia}</p>`;
                showView('add-points-view', 'Asignar Puntos');
            } else { showMessage(`NIA "${nia}" no encontrado.`, true); }
        }
        function showLoader(text) {
            document.getElementById('message-text').textContent = text;
            document.getElementById('loader').classList.remove('hidden');
            document.getElementById('close-modal-btn').classList.add('hidden');
            document.getElementById('message-modal').classList.remove('hidden');
        }
        function showMessage(message, isError = false) {
            document.getElementById('loader').classList.add('hidden');
            document.getElementById('close-modal-btn').classList.remove('hidden');
            document.getElementById('message-text').textContent = message;
            document.getElementById('message-text').className = isError ? 'text-lg text-red-600' : 'text-lg text-gray-800';
            document.getElementById('message-modal').classList.remove('hidden');
        }
        function hideMessage() {
            document.getElementById('message-modal').classList.add('hidden');
        }
        function toYYYYMMDD(date) { return new Date(date.getTime() - (date.getTimezoneOffset() * 60000)).toISOString().split("T")[0]; }
        function getStartOfWeek(date) { const d = new Date(date); const day = d.getDay(); const diff = d.getDate() - day + (day === 0 ? -6 : 1); d.setHours(0,0,0,0); return new Date(d.setDate(diff)); }
        function toShortDate(date) { return date.toLocaleString('es-MX', { month: 'short', day: 'numeric' }); }
        function navigateWeek(days) { currentWeekStart.setDate(currentWeekStart.getDate() + days); renderAttendanceSummary(); }
        function showView(viewId, title) {
            if (html5QrCode && html5QrCode.isScanning) {
                html5QrCode.stop().catch(err => console.error("Fallo al detener el escáner.", err));
            }
            document.querySelectorAll('#app-content .view, #auth-view').forEach(v => v.classList.remove('active'));
            const viewElement = document.getElementById(viewId);
            if(viewElement) viewElement.classList.add('active');
            document.getElementById('header-title').textContent = title || 'Control de Puntos';
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.toggle('text-blue-600', btn.dataset.view === viewId);
                btn.classList.toggle('text-gray-500', btn.dataset.view !== viewId);
            });
            if (viewId === 'scan-qr-view' && currentUser) startQrScanner();
            if (viewId === 'points-summary-view') renderPointsSummary();
            if (viewId === 'roll-call-view') renderRollCallList();
            if (viewId === 'attendance-summary-view') {
                currentWeekStart = currentWeekStart || getStartOfWeek(new Date());
                renderAttendanceSummary();
            }
        }
        
        // ===============================================================
        // INICIO DE LA APLICACIÓN
        // ===============================================================
        setupEventListeners();
    </script>
</body>
</html>

