import 'dart:math' as math;
import 'package:flutter/material.dart';
import 'package:flutter/scheduler.dart';

void main() {
  runApp(const RilesLiveApp());
}

enum AppThemeMode { light, dark, metroRed }

class StationNode {
  final String id;
  final String name;
  final String lineId;
  final Offset normPos;
  final String districtNote;
  final String hubConnection;
  final int baseCrowd;
  final bool labelOnMap;
  final bool isInterchange;

  const StationNode({
    required this.id,
    required this.name,
    required this.lineId,
    required this.normPos,
    required this.districtNote,
    required this.hubConnection,
    required this.baseCrowd,
    this.labelOnMap = false,
    this.isInterchange = false,
  });
}

class RailCorridor {
  final String id;
  final String code;
  final String fullName;
  final Color color;
  final String forwardDestination;
  final String backwardDestination;
  final List<StationNode> stations;

  const RailCorridor({
    required this.id,
    required this.code,
    required this.fullName,
    required this.color,
    required this.forwardDestination,
    required this.backwardDestination,
    required this.stations,
  });
}

class TrainUnit {
  final String id;
  final String carNumber;
  final String lineId;
  final bool forward;
  double position; // 0.0 .. stations.length - 1
  final double stationsPerSecond;
  final int basePassengers;

  TrainUnit({
    required this.id,
    required this.carNumber,
    required this.lineId,
    required this.forward,
    required this.position,
    required this.stationsPerSecond,
    required this.basePassengers,
  });
}

final List<RailCorridor> kCorridors = [
  const RailCorridor(
    id: 'LRT1',
    code: 'LRT-1',
    fullName: 'Light Rail Transit Line 1',
    color: Color(0xFF15803D),
    forwardDestination: 'Fernando Poe Jr.',
    backwardDestination: 'Baclaran',
    stations: [
      StationNode(
        id: 'l1_1',
        name: 'Fernando Poe Jr.',
        lineId: 'LRT1',
        normPos: Offset(0.42, 0.10),
        districtNote: 'Northern terminus in Quezon City near EDSA and Roosevelt commercial area.',
        hubConnection: 'EDSA / Roosevelt Ave.',
        baseCrowd: 135,
        labelOnMap: true,
      ),
      StationNode(
        id: 'l1_2',
        name: 'Balintawak',
        lineId: 'LRT1',
        normPos: Offset(0.31, 0.10),
        districtNote: 'Near Cloverleaf interchange and public market; heavy peak-hour commuter flow.',
        hubConnection: 'Cloverleaf / Public Market',
        baseCrowd: 150,
      ),
      StationNode(
        id: 'l1_3',
        name: 'Monumento',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.12),
        districtNote: 'Central Caloocan hub around Bonifacio Monument circle with city bus and jeepney links.',
        hubConnection: 'Bonifacio Circle',
        baseCrowd: 195,
        labelOnMap: true,
      ),
      StationNode(
        id: 'l1_4',
        name: '5th Avenue',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.19),
        districtNote: 'Serves residential blocks and light commercial shops along Rizal Avenue.',
        hubConnection: 'Rizal Ave. North',
        baseCrowd: 95,
      ),
      StationNode(
        id: 'l1_5',
        name: 'R. Papa',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.25),
        districtNote: 'Neighborhood stop near the Caloocan–Manila boundary.',
        hubConnection: 'R. Papa St.',
        baseCrowd: 90,
      ),
      StationNode(
        id: 'l1_6',
        name: 'Abad Santos',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.31),
        districtNote: 'Connects western Manila residential districts and local markets.',
        hubConnection: 'Abad Santos Ave.',
        baseCrowd: 105,
      ),
      StationNode(
        id: 'l1_7',
        name: 'Blumentritt',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.37),
        districtNote: 'High-activity market district and historic rail corridor in Sta. Cruz.',
        hubConnection: 'Blumentritt Market / PNR',
        baseCrowd: 155,
        labelOnMap: true,
      ),
      StationNode(
        id: 'l1_8',
        name: 'Tayuman',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.42),
        districtNote: 'Close to hospitals, clinics, and residential streets in Sta. Cruz.',
        hubConnection: 'Tayuman Medical Row',
        baseCrowd: 120,
      ),
      StationNode(
        id: 'l1_9',
        name: 'Bambang',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.47),
        districtNote: 'Known for medical supply stores and pharmacies along Bambang Street.',
        hubConnection: 'Bambang St.',
        baseCrowd: 100,
      ),
      StationNode(
        id: 'l1_10',
        name: 'Doroteo Jose',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.52),
        districtNote: 'Pedestrian concourse transfer to LRT-2 Recto Station in central Manila.',
        hubConnection: 'LRT-2 Recto Transfer',
        baseCrowd: 215,
        labelOnMap: true,
        isInterchange: true,
      ),
      StationNode(
        id: 'l1_11',
        name: 'Carriedo',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.58),
        districtNote: 'Adjacent to Quiapo Church, Plaza Miranda, and historic commercial lanes.',
        hubConnection: 'Quiapo / Plaza Miranda',
        baseCrowd: 175,
      ),
      StationNode(
        id: 'l1_12',
        name: 'Central Terminal',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.64),
        districtNote: 'Near Manila City Hall, Lawton transport stops, and Arroceros Park.',
        hubConnection: 'Lawton / City Hall',
        baseCrowd: 165,
      ),
      StationNode(
        id: 'l1_13',
        name: 'United Nations',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.70),
        districtNote: 'Serves Ermita offices, Rizal Park, and nearby academic institutions.',
        hubConnection: 'Ermita / Rizal Park',
        baseCrowd: 155,
      ),
      StationNode(
        id: 'l1_14',
        name: 'Pedro Gil',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.75),
        districtNote: 'Close to UP Manila, Philippine General Hospital, and Robinsons Manila.',
        hubConnection: 'UP Manila / PGH',
        baseCrowd: 165,
      ),
      StationNode(
        id: 'l1_15',
        name: 'Quirino',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.79),
        districtNote: 'Serves Malate residential streets and nearby schools.',
        hubConnection: 'Quirino Ave.',
        baseCrowd: 110,
      ),
      StationNode(
        id: 'l1_16',
        name: 'Vito Cruz',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.83),
        districtNote: 'Major university-belt stop near DLSU, St. Benilde, and Rizal Memorial.',
        hubConnection: 'DLSU / Taft U-Belt',
        baseCrowd: 200,
        labelOnMap: true,
      ),
      StationNode(
        id: 'l1_17',
        name: 'Gil Puyat',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.87),
        districtNote: 'Key bus and jeepney connection toward Makati CBD along Sen. Gil Puyat Ave.',
        hubConnection: 'Buendia Bus Corridor',
        baseCrowd: 185,
      ),
      StationNode(
        id: 'l1_18',
        name: 'Libertad',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.90),
        districtNote: 'Pasay stop near local markets and neighborhood routes.',
        hubConnection: 'Libertad Market',
        baseCrowd: 115,
      ),
      StationNode(
        id: 'l1_19',
        name: 'EDSA (LRT-1)',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.93),
        districtNote: 'Walkway link to MRT-3 Taft Avenue Station in Pasay.',
        hubConnection: 'MRT-3 Taft Interchange',
        baseCrowd: 225,
        labelOnMap: true,
        isInterchange: true,
      ),
      StationNode(
        id: 'l1_20',
        name: 'Baclaran',
        lineId: 'LRT1',
        normPos: Offset(0.22, 0.96),
        districtNote: 'Southern terminus near Baclaran Church and commercial market stalls.',
        hubConnection: 'Baclaran Hub',
        baseCrowd: 180,
      ),
    ],
  ),
  const RailCorridor(
    id: 'LRT2',
    code: 'LRT-2',
    fullName: 'Light Rail Transit Line 2',
    color: Color(0xFF2563EB),
    forwardDestination: 'Antipolo',
    backwardDestination: 'Recto',
    stations: [
      StationNode(
        id: 'l2_1',
        name: 'Recto',
        lineId: 'LRT2',
        normPos: Offset(0.25, 0.52),
        districtNote: 'Western terminus in Manila with walkway transfer to LRT-1 Doroteo Jose.',
        hubConnection: 'LRT-1 Doroteo Jose',
        baseCrowd: 175,
        labelOnMap: true,
        isInterchange: true,
      ),
      StationNode(
        id: 'l2_2',
        name: 'Legarda',
        lineId: 'LRT2',
        normPos: Offset(0.30, 0.52),
        districtNote: 'Serves eastern Manila students and commuters near Mendiola.',
        hubConnection: 'Legarda / Mendiola',
        baseCrowd: 120,
      ),
      StationNode(
        id: 'l2_3',
        name: 'Pureza',
        lineId: 'LRT2',
        normPos: Offset(0.36, 0.52),
        districtNote: 'Near PUP Sta. Mesa campus and student housing.',
        hubConnection: 'PUP Sta. Mesa',
        baseCrowd: 155,
      ),
      StationNode(
        id: 'l2_4',
        name: 'V. Mapa',
        lineId: 'LRT2',
        normPos: Offset(0.42, 0.52),
        districtNote: 'Along Ramon Magsaysay Boulevard serving Sta. Mesa and nearby neighborhoods.',
        hubConnection: 'R. Magsaysay Blvd.',
        baseCrowd: 135,
      ),
      StationNode(
        id: 'l2_5',
        name: 'J. Ruiz',
        lineId: 'LRT2',
        normPos: Offset(0.49, 0.52),
        districtNote: 'Serves San Juan commuters heading toward Gilmore and New Manila.',
        hubConnection: 'San Juan',
        baseCrowd: 105,
      ),
      StationNode(
        id: 'l2_6',
        name: 'Gilmore',
        lineId: 'LRT2',
        normPos: Offset(0.54, 0.45),
        districtNote: 'Known for electronics and computer shops along Gilmore Avenue.',
        hubConnection: 'Gilmore Ave.',
        baseCrowd: 125,
      ),
      StationNode(
        id: 'l2_7',
        name: 'Betty Go-Belmonte',
        lineId: 'LRT2',
        normPos: Offset(0.58, 0.36),
        districtNote: 'Serves quiet residential streets and Aurora Boulevard near Cubao.',
        hubConnection: 'New Manila / Aurora Blvd.',
        baseCrowd: 100,
      ),
      StationNode(
        id: 'l2_8',
        name: 'Cubao (LRT-2)',
        lineId: 'LRT2',
        normPos: Offset(0.64, 0.36),
        districtNote: 'Major Araneta City commercial hub with transfer access to MRT-3 Cubao.',
        hubConnection: 'Araneta City / MRT-3',
        baseCrowd: 220,
        labelOnMap: true,
        isInterchange: true,
      ),
      StationNode(
        id: 'l2_9',
        name: 'Anonas',
        lineId: 'LRT2',
        normPos: Offset(0.70, 0.36),
        districtNote: 'Serves Project 2, Project 3, and nearby colleges in Quezon City.',
        hubConnection: 'Anonas / Projects 2–3',
        baseCrowd: 130,
      ),
      StationNode(
        id: 'l2_10',
        name: 'Katipunan',
        lineId: 'LRT2',
        normPos: Offset(0.76, 0.36),
        districtNote: 'Key station for Ateneo de Manila, Miriam College, and UP Diliman routes.',
        hubConnection: 'Katipunan / UP Jeepneys',
        baseCrowd: 185,
        labelOnMap: true,
      ),
      StationNode(
        id: 'l2_11',
        name: 'Santolan',
        lineId: 'LRT2',
        normPos: Offset(0.81, 0.44),
        districtNote: 'Near Marikina River and transport terminals along Marcos Highway.',
        hubConnection: 'Santolan Terminal',
        baseCrowd: 145,
      ),
      StationNode(
        id: 'l2_12',
        name: 'Marikina-Pasig',
        lineId: 'LRT2',
        normPos: Offset(0.87, 0.47),
        districtNote: 'East Extension station along Marcos Highway near commercial centers.',
        hubConnection: 'Marcos Highway',
        baseCrowd: 160,
      ),
      StationNode(
        id: 'l2_13',
        name: 'Antipolo',
        lineId: 'LRT2',
        normPos: Offset(0.95, 0.47),
        districtNote: 'Eastern terminus in Masinag, Antipolo serving Rizal commuters.',
        hubConnection: 'Masinag, Antipolo',
        baseCrowd: 170,
        labelOnMap: true,
      ),
    ],
  ),
  const RailCorridor(
    id: 'MRT3',
    code: 'MRT-3',
    fullName: 'Metro Rail Transit Line 3',
    color: Color(0xFFF59E0B),
    forwardDestination: 'North Avenue',
    backwardDestination: 'Taft Avenue',
    stations: [
      StationNode(
        id: 'm3_1',
        name: 'Taft Avenue',
        lineId: 'MRT3',
        normPos: Offset(0.32, 0.92),
        districtNote: 'Southern terminus in Pasay connecting with LRT-1 EDSA Station.',
        hubConnection: 'LRT-1 EDSA Interchange',
        baseCrowd: 220,
        labelOnMap: true,
        isInterchange: true,
      ),
      StationNode(
        id: 'm3_2',
        name: 'Magallanes',
        lineId: 'MRT3',
        normPos: Offset(0.39, 0.85),
        districtNote: 'Located by the EDSA–SLEX interchange and Magallanes transport hub.',
        hubConnection: 'Magallanes / SLEX',
        baseCrowd: 150,
      ),
      StationNode(
        id: 'm3_3',
        name: 'Ayala',
        lineId: 'MRT3',
        normPos: Offset(0.45, 0.79),
        districtNote: 'Primary access point for Makati CBD offices, One Ayala, and Ayala Malls.',
        hubConnection: 'One Ayala / Makati CBD',
        baseCrowd: 230,
        labelOnMap: true,
      ),
      StationNode(
        id: 'm3_4',
        name: 'Buendia',
        lineId: 'MRT3',
        normPos: Offset(0.50, 0.73),
        districtNote: 'Serves northern Makati business offices along Sen. Gil Puyat Avenue.',
        hubConnection: 'Buendia / Makati Ave.',
        baseCrowd: 165,
      ),
      StationNode(
        id: 'm3_5',
        name: 'Guadalupe',
        lineId: 'MRT3',
        normPos: Offset(0.55, 0.67),
        districtNote: 'Busy bridge hub between Makati and Mandaluyong with river ferry and jeepney links.',
        hubConnection: 'Guadalupe Bridge / Ferry',
        baseCrowd: 195,
        labelOnMap: true,
      ),
      StationNode(
        id: 'm3_6',
        name: 'Boni',
        lineId: 'MRT3',
        normPos: Offset(0.60, 0.61),
        districtNote: 'Serves Mandaluyong residential and commercial corridors along Boni Avenue.',
        hubConnection: 'Boni Ave.',
        baseCrowd: 145,
      ),
      StationNode(
        id: 'm3_7',
        name: 'Shaw Boulevard',
        lineId: 'MRT3',
        normPos: Offset(0.64, 0.55),
        districtNote: 'Connects to Mandaluyong malls and cross-corridor routes toward Pasig.',
        hubConnection: 'Shaw Blvd.',
        baseCrowd: 185,
        labelOnMap: true,
      ),
      StationNode(
        id: 'm3_8',
        name: 'Ortigas',
        lineId: 'MRT3',
        normPos: Offset(0.64, 0.47),
        districtNote: 'Serves Ortigas Center business district and nearby commercial hubs.',
        hubConnection: 'Ortigas Center',
        baseCrowd: 205,
        labelOnMap: true,
      ),
      StationNode(
        id: 'm3_9',
        name: 'Santolan-Annapolis',
        lineId: 'MRT3',
        normPos: Offset(0.64, 0.41),
        districtNote: 'Near Camp Crame, Camp Aguinaldo, and Greenhills commercial area.',
        hubConnection: 'EDSA / Annapolis',
        baseCrowd: 135,
      ),
      StationNode(
        id: 'm3_10',
        name: 'Cubao (MRT-3)',
        lineId: 'MRT3',
        normPos: Offset(0.64, 0.36),
        districtNote: 'High-traffic Quezon City hub linking retail centers and LRT-2 Cubao.',
        hubConnection: 'Araneta City / LRT-2',
        baseCrowd: 225,
        isInterchange: true,
      ),
      StationNode(
        id: 'm3_11',
        name: 'GMA-Kamuning',
        lineId: 'MRT3',
        normPos: Offset(0.58, 0.28),
        districtNote: 'Serves media offices, Timog/Scout dining area, and East Avenue.',
        hubConnection: 'Kamuning / Timog',
        baseCrowd: 155,
      ),
      StationNode(
        id: 'm3_12',
        name: 'Quezon Avenue',
        lineId: 'MRT3',
        normPos: Offset(0.53, 0.22),
        districtNote: 'Major Quezon City hub with bus and PUV connections along Quezon Avenue.',
        hubConnection: 'Quezon Ave. / Centris',
        baseCrowd: 175,
        labelOnMap: true,
      ),
      StationNode(
        id: 'm3_13',
        name: 'North Avenue',
        lineId: 'MRT3',
        normPos: Offset(0.49, 0.16),
        districtNote: 'Northern terminus beside major Quezon City shopping malls and terminals.',
        hubConnection: 'North Ave. Transit Hub',
        baseCrowd: 215,
        labelOnMap: true,
      ),
    ],
  ),
];

class RilesLiveApp extends StatefulWidget {
  const RilesLiveApp({super.key});

  @override
  State<RilesLiveApp> createState() => _RilesLiveAppState();
}

class _RilesLiveAppState extends State<RilesLiveApp> {
  bool _launched = false;
  bool _showProfileSignIn = false;
  String _riderName = 'Commuter';
  AppThemeMode _themeMode = AppThemeMode.light;
  bool _autoAnimate = true;
  int _simulatedHour = 8;

  ThemeData _themeFor(AppThemeMode mode) {
    switch (mode) {
      case AppThemeMode.dark:
        return ThemeData(
          brightness: Brightness.dark,
          scaffoldBackgroundColor: const Color(0xFF0B0F17),
          colorScheme: ColorScheme.fromSeed(
            seedColor: const Color(0xFF10B981),
            secondary: const Color(0xFF3B82F6),
            tertiary: const Color(0xFFF59E0B),
            brightness: Brightness.dark,
          ),
          useMaterial3: true,
        );
      case AppThemeMode.metroRed:
        return ThemeData(
          brightness: Brightness.light,
          scaffoldBackgroundColor: const Color(0xFFFFF5F6),
          colorScheme: ColorScheme.fromSeed(
            seedColor: const Color(0xFFE11D48),
            primary: const Color(0xFFE11D48),
            secondary: const Color(0xFF2563EB),
            tertiary: const Color(0xFFF59E0B),
          ),
          useMaterial3: true,
        );
      case AppThemeMode.light:
        return ThemeData(
          brightness: Brightness.light,
          scaffoldBackgroundColor: const Color(0xFFF1F5F9),
          colorScheme: ColorScheme.fromSeed(
            seedColor: const Color(0xFF15803D),
            primary: const Color(0xFF15803D),
            secondary: const Color(0xFF2563EB),
            tertiary: const Color(0xFFF59E0B),
          ),
          useMaterial3: true,
        );
    }
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'RilesLive PH',
      debugShowCheckedModeBanner: false,
      theme: _themeFor(_themeMode),
      home: _launched
          ? CommuterWorkspace(
              riderName: _riderName,
              themeMode: _themeMode,
              autoAnimate: _autoAnimate,
              simulatedHour: _simulatedHour,
              onThemeChanged: (m) => setState(() => _themeMode = m),
              onAutoAnimateChanged: (v) => setState(() => _autoAnimate = v),
              onHourChanged: (h) => setState(() => _simulatedHour = h),
              onReturnIntro: () => setState(() {
                _launched = false;
                _showProfileSignIn = false;
              }),
            )
          : EntryScreen(
              showProfileSignIn: _showProfileSignIn,
              onToggleProfileSignIn: (v) => setState(() => _showProfileSignIn = v),
              onLaunch: (name) => setState(() {
                _riderName = name.trim().isEmpty ? 'Commuter' : name.trim();
                _launched = true;
              }),
            ),
    );
  }
}

class EntryScreen extends StatefulWidget {
  final bool showProfileSignIn;
  final ValueChanged<bool> onToggleProfileSignIn;
  final ValueChanged<String> onLaunch;

  const EntryScreen({
    super.key,
    required this.showProfileSignIn,
    required this.onToggleProfileSignIn,
    required this.onLaunch,
  });

  @override
  State<EntryScreen> createState() => _EntryScreenState();
}

class _EntryScreenState extends State<EntryScreen> {
  final TextEditingController _nameCtrl = TextEditingController(text: 'Commuter');
  final TextEditingController _emailCtrl =
      TextEditingController(text: 'rider@rileslive.ph');
  final TextEditingController _passCtrl = TextEditingController(text: '••••••••');
  bool _hidePass = true;

  @override
  void dispose() {
    _nameCtrl.dispose();
    _emailCtrl.dispose();
    _passCtrl.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final isDark = Theme.of(context).brightness == Brightness.dark;
    final accent = Theme.of(context).colorScheme.primary;

    return Scaffold(
      body: Container(
        decoration: BoxDecoration(
          gradient: LinearGradient(
            begin: Alignment.topLeft,
            end: Alignment.bottomRight,
            colors: isDark
                ? [
                    const Color(0xFF0B0F17),
                    const Color(0xFF111827),
                    const Color(0xFF064E3B).withValues(alpha: 0.35),
                  ]
                : [
                    const Color(0xFFECFDF5),
                    const Color(0xFFF8FAFC),
                    const Color(0xFFEFF6FF),
                  ],
          ),
        ),
        child: SafeArea(
          child: Center(
            child: SingleChildScrollView(
              padding: const EdgeInsets.all(20),
              child: ConstrainedBox(
                constraints: const BoxConstraints(maxWidth: 440),
                child: Column(
                  children: [
                    Container(
                      padding: const EdgeInsets.symmetric(
                        horizontal: 12,
                        vertical: 6,
                      ),
                      decoration: BoxDecoration(
                        color: isDark
                            ? Colors.white.withValues(alpha: 0.07)
                            : Colors.white,
                        borderRadius: BorderRadius.circular(999),
                        border: Border.all(
                          color: Colors.grey.withValues(alpha: 0.25),
                        ),
                      ),
                      child: const Row(
                        mainAxisSize: MainAxisSize.min,
                        children: [
                          Icon(Icons.train, size: 14),
                          SizedBox(width: 6),
                          Text(
                            'METRO MANILA RAIL TRACKER',
                            style: TextStyle(
                              fontSize: 11,
                              fontWeight: FontWeight.w800,
                              letterSpacing: 0.7,
                            ),
                          ),
                        ],
                      ),
                    ),
                    const SizedBox(height: 18),
                    Container(
                      width: 82,
                      height: 82,
                      decoration: BoxDecoration(
                        gradient: LinearGradient(
                          colors: [
                            accent,
                            const Color(0xFF2563EB),
                            const Color(0xFFF59E0B),
                          ],
                          begin: Alignment.topLeft,
                          end: Alignment.bottomRight,
                        ),
                        borderRadius: BorderRadius.circular(22),
                        boxShadow: [
                          BoxShadow(
                            color: accent.withValues(alpha: 0.25),
                            blurRadius: 18,
                            offset: const Offset(0, 8),
                          ),
                        ],
                      ),
                      child: const Icon(
                        Icons.directions_subway_rounded,
                        color: Colors.white,
                        size: 42,
                      ),
                    ),
                    const SizedBox(height: 16),
                    const Text(
                      'RILESLIVE PH',
                      style: TextStyle(
                        fontSize: 30,
                        fontWeight: FontWeight.w900,
                        letterSpacing: 1.1,
                      ),
                    ),
                    const SizedBox(height: 6),
                    const Text(
                      'Track LRT-1, LRT-2, and MRT-3 corridors, inspect station hubs, and check time-of-day crowd estimates.',
                      textAlign: TextAlign.center,
                      style: TextStyle(fontSize: 13.5, color: Colors.grey),
                    ),
                    const SizedBox(height: 18),
                    Wrap(
                      spacing: 8,
                      runSpacing: 8,
                      alignment: WrapAlignment.center,
                      children: kCorridors
                          .map(
                            (c) => Container(
                              padding: const EdgeInsets.symmetric(
                                horizontal: 12,
                                vertical: 6,
                              ),
                              decoration: BoxDecoration(
                                color: c.color.withValues(alpha: 0.12),
                                borderRadius: BorderRadius.circular(999),
                                border: Border.all(
                                  color: c.color.withValues(alpha: 0.4),
                                ),
                              ),
                              child: Row(
                                mainAxisSize: MainAxisSize.min,
                                children: [
                                  CircleAvatar(
                                    backgroundColor: c.color,
                                    radius: 5,
                                  ),
                                  const SizedBox(width: 6),
                                  Text(
                                    c.code,
                                    style: TextStyle(
                                      color: c.color,
                                      fontWeight: FontWeight.w800,
                                      fontSize: 12,
                                    ),
                                  ),
                                ],
                              ),
                            ),
                          )
                          .toList(),
                    ),
                    const SizedBox(height: 24),
                    if (!widget.showProfileSignIn) ...[
                      SizedBox(
                        width: double.infinity,
                        height: 50,
                        child: FilledButton.icon(
                          style: FilledButton.styleFrom(
                            backgroundColor: accent,
                            foregroundColor: Colors.white,
                            shape: RoundedRectangleBorder(
                              borderRadius: BorderRadius.circular(14),
                            ),
                          ),
                          onPressed: () => widget.onLaunch('Commuter'),
                          icon: const Icon(Icons.play_arrow_rounded),
                          label: const Text(
                            'GET STARTED',
                            style: TextStyle(
                              fontWeight: FontWeight.w800,
                              letterSpacing: 0.8,
                            ),
                          ),
                        ),
                      ),
                      const SizedBox(height: 10),
                      TextButton.icon(
                        onPressed: () => widget.onToggleProfileSignIn(true),
                        icon: const Icon(Icons.person_outline, size: 18),
                        label: const Text(
                          'Optional Rider Profile Sign-In',
                          style: TextStyle(fontWeight: FontWeight.w700),
                        ),
                      ),
                    ] else ...[
                      Card(
                        elevation: 0,
                        shape: RoundedRectangleBorder(
                          borderRadius: BorderRadius.circular(16),
                          side: BorderSide(
                            color: Colors.grey.withValues(alpha: 0.25),
                          ),
                        ),
                        child: Padding(
                          padding: const EdgeInsets.all(16),
                          child: Column(
                            crossAxisAlignment: CrossAxisAlignment.start,
                            children: [
                              Row(
                                mainAxisAlignment:
                                    MainAxisAlignment.spaceBetween,
                                children: [
                                  const Text(
                                    'RIDER PROFILE',
                                    style: TextStyle(
                                      fontWeight: FontWeight.w900,
                                      fontSize: 13,
                                    ),
                                  ),
                                  IconButton(
                                    visualDensity: VisualDensity.compact,
                                    icon: const Icon(Icons.close, size: 18),
                                    onPressed: () =>
                                        widget.onToggleProfileSignIn(false),
                                  ),
                                ],
                              ),
                              const SizedBox(height: 8),
                              TextField(
                                controller: _nameCtrl,
                                decoration: InputDecoration(
                                  labelText: 'Rider Name',
                                  prefixIcon: const Icon(Icons.badge_outlined),
                                  border: OutlineInputBorder(
                                    borderRadius: BorderRadius.circular(12),
                                  ),
                                ),
                              ),
                              const SizedBox(height: 10),
                              TextField(
                                controller: _emailCtrl,
                                decoration: InputDecoration(
                                  labelText: 'Email',
                                  prefixIcon: const Icon(Icons.email_outlined),
                                  border: OutlineInputBorder(
                                    borderRadius: BorderRadius.circular(12),
                                  ),
                                ),
                              ),
                              const SizedBox(height: 10),
                              TextField(
                                controller: _passCtrl,
                                obscureText: _hidePass,
                                decoration: InputDecoration(
                                  labelText: 'Passcode',
                                  prefixIcon: const Icon(Icons.lock_outline),
                                  suffixIcon: IconButton(
                                    icon: Icon(
                                      _hidePass
                                          ? Icons.visibility_off
                                          : Icons.visibility,
                                    ),
                                    onPressed: () =>
                                        setState(() => _hidePass = !_hidePass),
                                  ),
                                  border: OutlineInputBorder(
                                    borderRadius: BorderRadius.circular(12),
                                  ),
                                ),
                              ),
                              const SizedBox(height: 14),
                              SizedBox(
                                width: double.infinity,
                                height: 48,
                                child: FilledButton(
                                  style: FilledButton.styleFrom(
                                    backgroundColor: accent,
                                    foregroundColor: Colors.white,
                                    shape: RoundedRectangleBorder(
                                      borderRadius: BorderRadius.circular(12),
                                    ),
                                  ),
                                  onPressed: () =>
                                      widget.onLaunch(_nameCtrl.text),
                                  child: const Text(
                                    'OPEN LINE MAP',
                                    style: TextStyle(
                                      fontWeight: FontWeight.w800,
                                      letterSpacing: 0.6,
                                    ),
                                  ),
                                ),
                              ),
                            ],
                          ),
                        ),
                      ),
                    ],
                  ],
                ),
              ),
            ),
          ),
        ),
      ),
    );
  }
}

class CommuterWorkspace extends StatefulWidget {
  final String riderName;
  final AppThemeMode themeMode;
  final bool autoAnimate;
  final int simulatedHour;
  final ValueChanged<AppThemeMode> onThemeChanged;
  final ValueChanged<bool> onAutoAnimateChanged;
  final ValueChanged<int> onHourChanged;
  final VoidCallback onReturnIntro;

  const CommuterWorkspace({
    super.key,
    required this.riderName,
    required this.themeMode,
    required this.autoAnimate,
    required this.simulatedHour,
    required this.onThemeChanged,
    required this.onAutoAnimateChanged,
    required this.onHourChanged,
    required this.onReturnIntro,
  });

  @override
  State<CommuterWorkspace> createState() => _CommuterWorkspaceState();
}

class _CommuterWorkspaceState extends State<CommuterWorkspace>
    with SingleTickerProviderStateMixin {
  int _tabIndex = 0;
  String _selectedCorridor = 'ALL';
  StationNode? _selectedStation;
  String? _inspectedTrainId;
  Offset? _pointerLocal;
  Size _mapSize = Size.zero;

  Ticker? _ticker;
  Duration _prevElapsed = Duration.zero;
  late List<TrainUnit> _trains;

  @override
  void initState() {
    super.initState();
    _selectedStation = kCorridors[2].stations[2]; // Ayala
    _trains = [
      TrainUnit(
        id: 'L1-01',
        carNumber: 'LRV-104',
        lineId: 'LRT1',
        forward: true,
        position: 2.3,
        stationsPerSecond: 0.24,
        basePassengers: 185,
      ),
      TrainUnit(
        id: 'L1-02',
        carNumber: 'LRV-119',
        lineId: 'LRT1',
        forward: false,
        position: 14.6,
        stationsPerSecond: 0.22,
        basePassengers: 140,
      ),
      TrainUnit(
        id: 'L2-01',
        carNumber: 'LRV-202',
        lineId: 'LRT2',
        forward: true,
        position: 3.4,
        stationsPerSecond: 0.25,
        basePassengers: 150,
      ),
      TrainUnit(
        id: 'L2-02',
        carNumber: 'LRV-208',
        lineId: 'LRT2',
        forward: false,
        position: 9.2,
        stationsPerSecond: 0.23,
        basePassengers: 115,
      ),
      TrainUnit(
        id: 'M3-01',
        carNumber: 'CKD-311',
        lineId: 'MRT3',
        forward: true,
        position: 2.5,
        stationsPerSecond: 0.26,
        basePassengers: 210,
      ),
      TrainUnit(
        id: 'M3-02',
        carNumber: 'CKD-318',
        lineId: 'MRT3',
        forward: false,
        position: 8.4,
        stationsPerSecond: 0.25,
        basePassengers: 190,
      ),
    ];

    _ticker = createTicker((elapsed) {
      if (_prevElapsed == Duration.zero) {
        _prevElapsed = elapsed;
        return;
      }
      final dt = (elapsed - _prevElapsed).inMicroseconds / 1000000.0;
      _prevElapsed = elapsed;
      if (!mounted || !widget.autoAnimate || dt <= 0) return;

      setState(() {
        for (final train in _trains) {
          final corridor = _corridorById(train.lineId);
          final maxPos = (corridor.stations.length - 1).toDouble();
          final step = train.stationsPerSecond * dt.clamp(0.0, 0.1);
          if (train.forward) {
            train.position += step;
            if (train.position > maxPos) train.position = 0.0;
          } else {
            train.position -= step;
            if (train.position < 0.0) train.position = maxPos;
          }
        }
      });
    })..start();
  }

  @override
  void dispose() {
    _ticker?.dispose();
    super.dispose();
  }

  RailCorridor _corridorById(String id) =>
      kCorridors.firstWhere((c) => c.id == id, orElse: () => kCorridors.first);

  double _crowdFactor(int hour) {
    if ((hour >= 7 && hour <= 9) || (hour >= 17 && hour <= 20)) return 1.85;
    if ((hour >= 6 && hour < 7) ||
        (hour > 9 && hour <= 11) ||
        (hour >= 15 && hour < 17)) {
      return 1.25;
    }
    if (hour >= 21 || hour < 6) return 0.55;
    return 1.0;
  }

  int _estimatedStationPeople(StationNode station, int hour) {
    final offset = (station.name.length * 17 + hour * 29) % 27 - 13;
    final count = (station.baseCrowd * _crowdFactor(hour) + offset).round();
    return math.max(18, count);
  }

  String _crowdTier(double ratio) {
    if (ratio >= 1.55) return 'HEAVY';
    if (ratio >= 1.05) return 'MODERATE';
    return 'LIGHT';
  }

  Color _crowdBadgeColor(String tier) {
    if (tier.startsWith('HEAVY') || tier.startsWith('HIGH')) {
      return const Color(0xFFDC2626);
    }
    if (tier.startsWith('MODERATE')) return const Color(0xFFD97706);
    return const Color(0xFF16A34A);
  }

  String _commuteAdvice(int hour) {
    if ((hour >= 7 && hour <= 9) || (hour >= 17 && hour <= 20)) {
      return 'Peak commute window: plan to reach the station 20–30 minutes early and expect full cars.';
    }
    if ((hour >= 6 && hour < 7) || (hour >= 15 && hour < 17)) {
      return 'Building traffic: aim to arrive 10–15 minutes early before platform queues grow.';
    }
    return 'Off-peak window: arriving 5–10 minutes before your train is generally sufficient.';
  }

  Offset _trainScreenPos(TrainUnit train, RailCorridor corridor, Size size) {
    final stations = corridor.stations;
    final i0 = train.position.floor().clamp(0, stations.length - 1);
    final i1 = (i0 + 1).clamp(0, stations.length - 1);
    final frac = (train.position - i0).clamp(0.0, 1.0);
    final p0 = stations[i0].normPos;
    final p1 = stations[i1].normPos;
    final nx = p0.dx + (p1.dx - p0.dx) * frac;
    final ny = p0.dy + (p1.dy - p0.dy) * frac;
    return Offset(nx * size.width, ny * size.height);
  }

  TrainUnit? _hitTrain(Offset localPos, Size size) {
    if (size.isEmpty) return null;
    final visible = _selectedCorridor == 'ALL'
        ? _trains
        : _trains.where((t) => t.lineId == _selectedCorridor).toList();

    TrainUnit? found;
    double best = 26.0;
    for (final tr in visible) {
      final cor = _corridorById(tr.lineId);
      final pt = _trainScreenPos(tr, cor, size);
      final d = (pt - localPos).distance;
      if (d < best) {
        best = d;
        found = tr;
      }
    }
    return found;
  }

  void _onMapHover(Offset localPos) {
    final hit = _hitTrain(localPos, _mapSize);
    setState(() {
      _pointerLocal = localPos;
      _inspectedTrainId = hit?.id;
    });
  }

  void _onMapTap(Offset localPos, Size size) {
    final hitTrain = _hitTrain(localPos, size);
    if (hitTrain != null) {
      setState(() {
        _pointerLocal = localPos;
        _inspectedTrainId = hitTrain.id;
      });
      return;
    }

    final visibleCorridors = _selectedCorridor == 'ALL'
        ? kCorridors
        : kCorridors.where((c) => c.id == _selectedCorridor).toList();

    StationNode? closest;
    double bestDist = 30.0;
    for (final cor in visibleCorridors) {
      for (final st in cor.stations) {
        final pt = Offset(
          st.normPos.dx * size.width,
          st.normPos.dy * size.height,
        );
        final d = (pt - localPos).distance;
        if (d < bestDist) {
          bestDist = d;
          closest = st;
        }
      }
    }

    if (closest != null) {
      setState(() {
        _selectedStation = closest;
        _inspectedTrainId = null;
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    final views = [
      _buildMapTab(),
      _buildTimingTab(),
      _buildSettingsTab(),
    ];

    return Scaffold(
      appBar: AppBar(
        leading: IconButton(
          tooltip: 'Intro screen',
          icon: const Icon(Icons.arrow_back),
          onPressed: widget.onReturnIntro,
        ),
        title: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text(
              'RILESLIVE PH',
              style: TextStyle(
                fontWeight: FontWeight.w900,
                letterSpacing: 0.7,
                fontSize: 17,
              ),
            ),
            Text(
              '${widget.riderName} • Metro Manila Rail',
              style: const TextStyle(fontSize: 11, color: Colors.grey),
            ),
          ],
        ),
        actions: [
          Padding(
            padding: const EdgeInsets.only(right: 12),
            child: Chip(
              avatar: const Icon(Icons.schedule, size: 15),
              label: Text(
                '${widget.simulatedHour.toString().padLeft(2, '0')}:00',
                style: const TextStyle(fontWeight: FontWeight.w800),
              ),
            ),
          ),
        ],
      ),
      body: SafeArea(child: views[_tabIndex]),
      bottomNavigationBar: NavigationBar(
        selectedIndex: _tabIndex,
        onDestinationSelected: (i) => setState(() => _tabIndex = i),
        destinations: const [
          NavigationDestination(
            icon: Icon(Icons.map_outlined),
            selectedIcon: Icon(Icons.map),
            label: 'Line Map',
          ),
          NavigationDestination(
            icon: Icon(Icons.schedule_outlined),
            selectedIcon: Icon(Icons.schedule),
            label: 'Timing',
          ),
          NavigationDestination(
            icon: Icon(Icons.settings_outlined),
            selectedIcon: Icon(Icons.settings),
            label: 'Settings',
          ),
        ],
      ),
    );
  }

  Widget _buildMapTab() {
    final visibleCorridors = _selectedCorridor == 'ALL'
        ? kCorridors
        : kCorridors.where((c) => c.id == _selectedCorridor).toList();
    final visibleTrains = _selectedCorridor == 'ALL'
        ? _trains
        : _trains.where((t) => t.lineId == _selectedCorridor).toList();

    final inspectedTrain = _inspectedTrainId == null
        ? null
        : _trains.where((t) => t.id == _inspectedTrainId).firstOrNull;

    return Column(
      children: [
        Padding(
          padding: const EdgeInsets.fromLTRB(12, 8, 12, 6),
          child: SingleChildScrollView(
            scrollDirection: Axis.horizontal,
            child: Row(
              children: [
                ChoiceChip(
                  label: const Text(
                    'ALL LINES',
                    style: TextStyle(fontWeight: FontWeight.w800),
                  ),
                  selected: _selectedCorridor == 'ALL',
                  selectedColor: const Color(0xFF0F172A),
                  labelStyle: TextStyle(
                    color: _selectedCorridor == 'ALL' ? Colors.white : null,
                  ),
                  onSelected: (_) => setState(() {
                    _selectedCorridor = 'ALL';
                    _inspectedTrainId = null;
                  }),
                ),
                const SizedBox(width: 8),
                ...kCorridors.map((cor) {
                  final active = _selectedCorridor == cor.id;
                  return Padding(
                    padding: const EdgeInsets.only(right: 8),
                    child: ChoiceChip(
                      label: Text(
                        cor.code,
                        style: TextStyle(
                          fontWeight: FontWeight.w800,
                          color: active ? Colors.white : cor.color,
                        ),
                      ),
                      selected: active,
                      selectedColor: cor.color,
                      backgroundColor: cor.color.withValues(alpha: 0.1),
                      onSelected: (_) => setState(() {
                        _selectedCorridor = cor.id;
                        _inspectedTrainId = null;
                      }),
                    ),
                  );
                }),
              ],
            ),
          ),
        ),
        Expanded(
          child: Padding(
            padding: const EdgeInsets.symmetric(horizontal: 12),
            child: Card(
              elevation: 0,
              shape: RoundedRectangleBorder(
                borderRadius: BorderRadius.circular(16),
                side: BorderSide(
                  color: Theme.of(context).dividerColor.withValues(alpha: 0.35),
                ),
              ),
              clipBehavior: Clip.antiAlias,
              child: LayoutBuilder(
                builder: (context, constraints) {
                  final size = Size(constraints.maxWidth, constraints.maxHeight);
                  _mapSize = size;

                  return MouseRegion(
                    onHover: (e) => _onMapHover(e.localPosition),
                    onExit: (_) => setState(() {
                      _inspectedTrainId = null;
                      _pointerLocal = null;
                    }),
                    child: GestureDetector(
                      onTapDown: (d) => _onMapTap(d.localPosition, size),
                      child: Stack(
                        children: [
                          CustomPaint(
                            size: size,
                            painter: _RailNetworkPainter(
                              corridors: visibleCorridors,
                              trains: visibleTrains,
                              selectedStationId: _selectedStation?.id,
                              highlightedTrainId: _inspectedTrainId,
                              isDark:
                                  Theme.of(context).brightness == Brightness.dark,
                              trainPosFn: (tr, cor) =>
                                  _trainScreenPos(tr, cor, size),
                            ),
                          ),
                          if (inspectedTrain != null)
                            _buildTrainTelemetryCard(inspectedTrain, size),
                        ],
                      ),
                    ),
                  );
                },
              ),
            ),
          ),
        ),
        Padding(
          padding: const EdgeInsets.fromLTRB(12, 8, 12, 10),
          child: _selectedStation == null
              ? const Card(
                  child: Padding(
                    padding: EdgeInsets.all(12),
                    child: Center(
                      child: Text(
                        'Select a station on the map to inspect hub info and estimated crowd.',
                      ),
                    ),
                  ),
                )
              : _buildStationCard(_selectedStation!),
        ),
      ],
    );
  }

  Widget _buildTrainTelemetryCard(TrainUnit train, Size mapSize) {
    final corridor = _corridorById(train.lineId);
    final trainPos = _trainScreenPos(train, corridor, mapSize);
    final anchor = _pointerLocal ?? trainPos;

    final stations = corridor.stations;
    final i0 = train.position.floor().clamp(0, stations.length - 1);
    final i1 = (i0 + 1).clamp(0, stations.length - 1);
    final nearStation = stations[i0];
    final nextStation = train.forward
        ? stations[i1]
        : stations[(i0 - 1).clamp(0, stations.length - 1)];

    final segDelta = train.forward
        ? (i1 - train.position).abs()
        : (train.position - i0).abs();
    final etaMins = math.max(1, (segDelta * 2.2).round());

    final estPax =
        (train.basePassengers * _crowdFactor(widget.simulatedHour)).round();
    final loadTier = _crowdTier(estPax / 180.0);

    const boxW = 252.0;
    const boxH = 122.0;
    final left = (anchor.dx + 14)
        .clamp(10.0, math.max(10.0, mapSize.width - boxW - 10.0))
        .toDouble();
    final top = (anchor.dy - boxH / 2)
        .clamp(10.0, math.max(10.0, mapSize.height - boxH - 10.0))
        .toDouble();

    return Positioned(
      left: left,
      top: top,
      width: boxW,
      child: IgnorePointer(
        child: Material(
          elevation: 8,
          borderRadius: BorderRadius.circular(14),
          color: Theme.of(context).brightness == Brightness.dark
              ? const Color(0xFF1E293B)
              : Colors.white,
          child: Container(
            padding: const EdgeInsets.all(10),
            decoration: BoxDecoration(
              borderRadius: BorderRadius.circular(14),
              border: Border.all(color: corridor.color, width: 1.8),
            ),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              mainAxisSize: MainAxisSize.min,
              children: [
                Row(
                  children: [
                    Container(
                      padding: const EdgeInsets.symmetric(
                        horizontal: 7,
                        vertical: 2,
                      ),
                      decoration: BoxDecoration(
                        color: corridor.color,
                        borderRadius: BorderRadius.circular(6),
                      ),
                      child: Text(
                        '${train.id} • ${train.carNumber}',
                        style: const TextStyle(
                          color: Colors.white,
                          fontSize: 10.5,
                          fontWeight: FontWeight.w900,
                        ),
                      ),
                    ),
                    const Spacer(),
                    Text(
                      '$loadTier (~$estPax)',
                      style: TextStyle(
                        fontSize: 10.5,
                        fontWeight: FontWeight.w800,
                        color: _crowdBadgeColor(loadTier),
                      ),
                    ),
                  ],
                ),
                const SizedBox(height: 5),
                Text(
                  'To ${train.forward ? corridor.forwardDestination : corridor.backwardDestination}',
                  maxLines: 1,
                  overflow: TextOverflow.ellipsis,
                  style: const TextStyle(
                    fontSize: 11,
                    fontWeight: FontWeight.w800,
                  ),
                ),
                const SizedBox(height: 2),
                Text(
                  'Past ${nearStation.name} → Next: ${nextStation.name}',
                  maxLines: 1,
                  overflow: TextOverflow.ellipsis,
                  style: const TextStyle(fontSize: 11, color: Colors.grey),
                ),
                const SizedBox(height: 3),
                Text(
                  'Next stop ETA ~$etaMins min • ${(train.stationsPerSecond * 140).round()} km/h sim',
                  maxLines: 1,
                  overflow: TextOverflow.ellipsis,
                  style: TextStyle(
                    fontSize: 11,
                    fontWeight: FontWeight.w700,
                    color: corridor.color,
                  ),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }

  Widget _buildStationCard(StationNode station) {
    final corridor = _corridorById(station.lineId);
    final people = _estimatedStationPeople(station, widget.simulatedHour);
    final tier = _crowdTier(people / station.baseCrowd);

    final corridorTrains =
        _trains.where((t) => t.lineId == station.lineId).toList();
    final stIdx = corridor.stations.indexWhere((s) => s.id == station.id);
    String etaText = 'Tracking active';
    if (corridorTrains.isNotEmpty && stIdx != -1) {
      double best = 999;
      for (final tr in corridorTrains) {
        final d = (tr.position - stIdx).abs();
        if (d < best) {
          best = d;
          final mins = (best * 2.0).clamp(1, 30).round();
          etaText = best < 0.4
              ? 'Train ${tr.id} (${tr.carNumber}) arriving now'
              : 'Train ${tr.id} (${tr.carNumber}) in ~$mins min';
        }
      }
    }

    return Card(
      elevation: 0,
      margin: EdgeInsets.zero,
      shape: RoundedRectangleBorder(
        borderRadius: BorderRadius.circular(16),
        side: BorderSide(
          color: corridor.color.withValues(alpha: 0.45),
          width: 1.4,
        ),
      ),
      child: Padding(
        padding: const EdgeInsets.symmetric(horizontal: 14, vertical: 10),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Row(
              children: [
                Container(
                  padding: const EdgeInsets.symmetric(
                    horizontal: 8,
                    vertical: 3,
                  ),
                  decoration: BoxDecoration(
                    color: corridor.color,
                    borderRadius: BorderRadius.circular(6),
                  ),
                  child: Text(
                    corridor.code,
                    style: const TextStyle(
                      color: Colors.white,
                      fontWeight: FontWeight.w900,
                      fontSize: 11.5,
                    ),
                  ),
                ),
                const SizedBox(width: 8),
                Expanded(
                  child: Text(
                    station.name,
                    maxLines: 1,
                    overflow: TextOverflow.ellipsis,
                    style: const TextStyle(
                      fontWeight: FontWeight.w900,
                      fontSize: 16,
                    ),
                  ),
                ),
                const SizedBox(width: 8),
                Container(
                  padding: const EdgeInsets.symmetric(
                    horizontal: 8,
                    vertical: 3,
                  ),
                  decoration: BoxDecoration(
                    color: _crowdBadgeColor(tier).withValues(alpha: 0.14),
                    borderRadius: BorderRadius.circular(8),
                    border: Border.all(
                      color: _crowdBadgeColor(tier).withValues(alpha: 0.35),
                    ),
                  ),
                  child: Text(
                    '$tier • ~$people',
                    style: TextStyle(
                      color: _crowdBadgeColor(tier),
                      fontWeight: FontWeight.w800,
                      fontSize: 11,
                    ),
                  ),
                ),
              ],
            ),
            const SizedBox(height: 4),
            Row(
              children: [
                Icon(Icons.directions_subway, size: 14, color: corridor.color),
                const SizedBox(width: 4),
                Expanded(
                  child: Text(
                    etaText,
                    maxLines: 1,
                    overflow: TextOverflow.ellipsis,
                    style: TextStyle(
                      fontWeight: FontWeight.w800,
                      fontSize: 12,
                      color: corridor.color,
                    ),
                  ),
                ),
                Text(
                  station.hubConnection,
                  style: const TextStyle(
                    fontSize: 11,
                    fontWeight: FontWeight.w700,
                    color: Colors.grey,
                  ),
                ),
              ],
            ),
            const SizedBox(height: 5),
            Text(
              station.districtNote,
              maxLines: 2,
              overflow: TextOverflow.ellipsis,
              style: const TextStyle(fontSize: 12.5),
            ),
            const SizedBox(height: 4),
            Text(
              _commuteAdvice(widget.simulatedHour),
              maxLines: 1,
              overflow: TextOverflow.ellipsis,
              style: const TextStyle(fontSize: 11.5, color: Colors.grey),
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildTimingTab() {
    final factor = _crowdFactor(widget.simulatedHour);
    final summary = factor >= 1.7
        ? 'HIGH (RUSH HOUR)'
        : factor >= 1.2
            ? 'MODERATE'
            : 'LOW';
    final badgeColor = _crowdBadgeColor(summary);

    const windows = [
      ('05:00 – 06:59', 'Early & Pre-Rush', 'LIGHT', '+10 min buffer'),
      ('07:00 – 09:59', 'Morning Peak', 'HEAVY', '+25 min buffer'),
      ('10:00 – 14:59', 'Midday Flow', 'MODERATE', '+10 min buffer'),
      ('15:00 – 16:59', 'Afternoon Buildup', 'MODERATE', '+15 min buffer'),
      ('17:00 – 20:59', 'Evening Rush', 'HEAVY', '+30 min buffer'),
      ('21:00 – 22:59', 'Late Night Wind-Down', 'LIGHT', '+5 min buffer'),
    ];

    return ListView(
      padding: const EdgeInsets.all(16),
      children: [
        Card(
          elevation: 0,
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(16),
            side: BorderSide(color: badgeColor.withValues(alpha: 0.45)),
          ),
          child: Padding(
            padding: const EdgeInsets.all(16),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Row(
                  mainAxisAlignment: MainAxisAlignment.spaceBetween,
                  children: [
                    const Text(
                      'COMMUTE TIMING & CROWD WINDOW',
                      style:
                          TextStyle(fontWeight: FontWeight.w900, fontSize: 14),
                    ),
                    Container(
                      padding: const EdgeInsets.symmetric(
                        horizontal: 10,
                        vertical: 4,
                      ),
                      decoration: BoxDecoration(
                        color: badgeColor.withValues(alpha: 0.14),
                        borderRadius: BorderRadius.circular(999),
                      ),
                      child: Text(
                        '${widget.simulatedHour.toString().padLeft(2, '0')}:00',
                        style: TextStyle(
                          fontWeight: FontWeight.w900,
                          fontSize: 12,
                          color: badgeColor,
                        ),
                      ),
                    ),
                  ],
                ),
                const SizedBox(height: 8),
                Text(
                  'Crowd level: $summary (${factor.toStringAsFixed(2)}x baseline)',
                  style: TextStyle(
                    fontWeight: FontWeight.w800,
                    fontSize: 15,
                    color: badgeColor,
                  ),
                ),
                const SizedBox(height: 6),
                Text(_commuteAdvice(widget.simulatedHour)),
                const SizedBox(height: 14),
                const Text(
                  'Slide simulated hour (05:00 – 22:00):',
                  style: TextStyle(fontWeight: FontWeight.w700, fontSize: 12.5),
                ),
                Slider(
                  value: widget.simulatedHour.toDouble(),
                  min: 5,
                  max: 22,
                  divisions: 17,
                  label: '${widget.simulatedHour.toString().padLeft(2, '0')}:00',
                  onChanged: (v) => widget.onHourChanged(v.round()),
                ),
              ],
            ),
          ),
        ),
        const SizedBox(height: 14),
        const Text(
          'DAILY COMMUTE WINDOWS',
          style: TextStyle(
            fontWeight: FontWeight.w900,
            fontSize: 12.5,
            letterSpacing: 0.6,
          ),
        ),
        const SizedBox(height: 8),
        ...windows.map((w) {
          final isCurrentBand = _isHourInWindow(widget.simulatedHour, w.$1);
          final tierColor = _crowdBadgeColor(w.$3);
          return Padding(
            padding: const EdgeInsets.only(bottom: 8),
            child: Card(
              elevation: 0,
              shape: RoundedRectangleBorder(
                borderRadius: BorderRadius.circular(14),
                side: BorderSide(
                  color: isCurrentBand
                      ? tierColor
                      : Colors.grey.withValues(alpha: 0.22),
                  width: isCurrentBand ? 1.5 : 1.0,
                ),
              ),
              child: ListTile(
                dense: true,
                title: Text(
                  '${w.$1} • ${w.$2}',
                  style: const TextStyle(fontWeight: FontWeight.w800),
                ),
                subtitle: Text('Recommended lead time: ${w.$4}'),
                trailing: Container(
                  padding:
                      const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
                  decoration: BoxDecoration(
                    color: tierColor.withValues(alpha: 0.14),
                    borderRadius: BorderRadius.circular(8),
                  ),
                  child: Text(
                    w.$3,
                    style: TextStyle(
                      color: tierColor,
                      fontWeight: FontWeight.w900,
                      fontSize: 11,
                    ),
                  ),
                ),
              ),
            ),
          );
        }),
        const SizedBox(height: 8),
        const Text(
          'CORRIDOR SNAPSHOT AT SELECTED HOUR',
          style: TextStyle(
            fontWeight: FontWeight.w900,
            fontSize: 12.5,
            letterSpacing: 0.6,
          ),
        ),
        const SizedBox(height: 8),
        ...kCorridors.map((cor) {
          final hub = cor.stations[cor.stations.length ~/ 2];
          final est = _estimatedStationPeople(hub, widget.simulatedHour);
          return Padding(
            padding: const EdgeInsets.only(bottom: 8),
            child: Card(
              elevation: 0,
              shape: RoundedRectangleBorder(
                borderRadius: BorderRadius.circular(14),
                side: BorderSide(color: cor.color.withValues(alpha: 0.35)),
              ),
              child: ListTile(
                leading: CircleAvatar(
                  backgroundColor: cor.color,
                  radius: 14,
                  child: Text(
                    cor.code.substring(0, 2),
                    style: const TextStyle(
                      color: Colors.white,
                      fontSize: 10,
                      fontWeight: FontWeight.w900,
                    ),
                  ),
                ),
                title: Text(
                  '${cor.code} — ${cor.fullName}',
                  style: const TextStyle(
                    fontWeight: FontWeight.w800,
                    fontSize: 13.5,
                  ),
                ),
                subtitle: Text(
                  '${cor.stations.length} stations • Sample hub (${hub.name}): ~$est commuters',
                  style: const TextStyle(fontSize: 12),
                ),
              ),
            ),
          );
        }),
      ],
    );
  }

  bool _isHourInWindow(int hour, String range) {
    if (range.startsWith('05:00')) return hour >= 5 && hour <= 6;
    if (range.startsWith('07:00')) return hour >= 7 && hour <= 9;
    if (range.startsWith('10:00')) return hour >= 10 && hour <= 14;
    if (range.startsWith('15:00')) return hour >= 15 && hour <= 16;
    if (range.startsWith('17:00')) return hour >= 17 && hour <= 20;
    return hour >= 21;
  }

  Widget _buildSettingsTab() {
    return ListView(
      padding: const EdgeInsets.all(16),
      children: [
        Card(
          elevation: 0,
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(16),
            side: BorderSide(color: Colors.grey.withValues(alpha: 0.25)),
          ),
          child: ListTile(
            leading: CircleAvatar(
              backgroundColor:
                  Theme.of(context).colorScheme.primary.withValues(alpha: 0.14),
              child: Icon(
                Icons.person,
                color: Theme.of(context).colorScheme.primary,
              ),
            ),
            title: Text(
              widget.riderName,
              style: const TextStyle(fontWeight: FontWeight.w900),
            ),
            subtitle: const Text('Local Commuter Session • No login required'),
            trailing: TextButton(
              onPressed: widget.onReturnIntro,
              child: const Text('Intro'),
            ),
          ),
        ),
        const SizedBox(height: 18),
        const Text(
          'THEME APPEARANCE',
          style: TextStyle(fontWeight: FontWeight.w900, fontSize: 13),
        ),
        const SizedBox(height: 8),
        SegmentedButton<AppThemeMode>(
          segments: const [
            ButtonSegment(value: AppThemeMode.light, label: Text('Light')),
            ButtonSegment(value: AppThemeMode.dark, label: Text('Dark')),
            ButtonSegment(value: AppThemeMode.metroRed, label: Text('Metro Red')),
          ],
          selected: {widget.themeMode},
          onSelectionChanged: (s) {
            if (s.isNotEmpty) widget.onThemeChanged(s.first);
          },
        ),
        const SizedBox(height: 18),
        Card(
          elevation: 0,
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(16),
            side: BorderSide(color: Colors.grey.withValues(alpha: 0.25)),
          ),
          child: Column(
            children: [
              SwitchListTile(
                title: const Text(
                  'Live Train Animation',
                  style: TextStyle(fontWeight: FontWeight.w700),
                ),
                subtitle:
                    const Text('Smoothly move trains along active corridors'),
                value: widget.autoAnimate,
                onChanged: widget.onAutoAnimateChanged,
              ),
              const Divider(height: 1),
              ListTile(
                title: const Text(
                  'Simulated Clock Hour',
                  style: TextStyle(fontWeight: FontWeight.w700),
                ),
                subtitle: Text(
                  '${widget.simulatedHour.toString().padLeft(2, '0')}:00 — ${_crowdTier(_crowdFactor(widget.simulatedHour))} load',
                ),
                trailing: SizedBox(
                  width: 140,
                  child: Slider(
                    value: widget.simulatedHour.toDouble(),
                    min: 5,
                    max: 22,
                    divisions: 17,
                    onChanged: (v) => widget.onHourChanged(v.round()),
                  ),
                ),
              ),
            ],
          ),
        ),
        const SizedBox(height: 18),
        const Text(
          'MAP CORRIDOR FILTER',
          style: TextStyle(fontWeight: FontWeight.w900, fontSize: 13),
        ),
        const SizedBox(height: 8),
        Wrap(
          spacing: 8,
          runSpacing: 8,
          children: [
            ChoiceChip(
              label: const Text('All Lines'),
              selected: _selectedCorridor == 'ALL',
              onSelected: (_) => setState(() => _selectedCorridor = 'ALL'),
            ),
            ...kCorridors.map(
              (c) => ChoiceChip(
                label: Text(c.code),
                selected: _selectedCorridor == c.id,
                onSelected: (_) => setState(() => _selectedCorridor = c.id),
              ),
            ),
          ],
        ),
        const SizedBox(height: 16),
        OutlinedButton.icon(
          onPressed: () {
            widget.onThemeChanged(AppThemeMode.light);
            widget.onAutoAnimateChanged(true);
            widget.onHourChanged(8);
            setState(() => _selectedCorridor = 'ALL');
          },
          icon: const Icon(Icons.refresh),
          label: const Text('Reset Simulation & Preferences'),
        ),
      ],
    );
  }
}

class _RailNetworkPainter extends CustomPainter {
  final List<RailCorridor> corridors;
  final List<TrainUnit> trains;
  final String? selectedStationId;
  final String? highlightedTrainId;
  final bool isDark;
  final Offset Function(TrainUnit train, RailCorridor corridor) trainPosFn;

  _RailNetworkPainter({
    required this.corridors,
    required this.trains,
    required this.selectedStationId,
    required this.highlightedTrainId,
    required this.isDark,
    required this.trainPosFn,
  });

  @override
  void paint(Canvas canvas, Size size) {
    final bgColor = isDark ? const Color(0xFF0F172A) : const Color(0xFFF8FAFC);
    canvas.drawRect(
      Rect.fromLTWH(0, 0, size.width, size.height),
      Paint()..color = bgColor,
    );

    final gridPaint = Paint()
      ..color = (isDark ? Colors.white : Colors.black).withValues(alpha: 0.03)
      ..strokeWidth = 1;
    const step = 34.0;
    for (double x = 0; x < size.width; x += step) {
      canvas.drawLine(Offset(x, 0), Offset(x, size.height), gridPaint);
    }
    for (double y = 0; y < size.height; y += step) {
      canvas.drawLine(Offset(0, y), Offset(size.width, y), gridPaint);
    }

    // Manila Bay, Pasig River & Marikina River
    final waterPaint = Paint()
      ..color = isDark ? const Color(0xFF172554) : const Color(0xFFBAE6FD);
    canvas.drawRect(
      Rect.fromLTWH(0, 0, size.width * 0.125, size.height),
      waterPaint,
    );

    final riverPaint = Paint()
      ..color = waterPaint.color
      ..strokeWidth = 8.5
      ..strokeCap = StrokeCap.round
      ..style = PaintingStyle.stroke;
    final pasigPath = Path()
      ..moveTo(size.width * 0.125, size.height * 0.56)
      ..quadraticBezierTo(
        size.width * 0.38,
        size.height * 0.54,
        size.width * 0.57,
        size.height * 0.67,
      );
    canvas.drawPath(pasigPath, riverPaint);

    final marikinaPath = Path()
      ..moveTo(size.width * 0.82, 0)
      ..quadraticBezierTo(
        size.width * 0.80,
        size.height * 0.38,
        size.width * 0.77,
        size.height * 0.64,
      );
    canvas.drawPath(
      marikinaPath,
      Paint()
        ..color = waterPaint.color.withValues(alpha: 0.75)
        ..strokeWidth = 6
        ..style = PaintingStyle.stroke,
    );

    // PNR south/north corridor reference line
    final pnrPath = Path()
      ..moveTo(size.width * 0.22, size.height * 0.37)
      ..lineTo(size.width * 0.33, size.height * 0.45)
      ..lineTo(size.width * 0.33, size.height * 0.86)
      ..lineTo(size.width * 0.53, size.height * 0.98);
    canvas.drawPath(
      pnrPath,
      Paint()
        ..color = const Color(0xFFF97316).withValues(alpha: 0.45)
        ..strokeWidth = 3.2
        ..style = PaintingStyle.stroke,
    );

    final geoStyle = TextStyle(
      fontSize: 9,
      fontStyle: FontStyle.italic,
      fontWeight: FontWeight.w700,
      color: isDark
          ? Colors.lightBlueAccent.withValues(alpha: 0.55)
          : const Color(0xFF0369A1).withValues(alpha: 0.75),
    );
    TextPainter(
      text: TextSpan(text: 'Manila Bay', style: geoStyle),
      textDirection: TextDirection.ltr,
    )
      ..layout()
      ..paint(canvas, Offset(6, size.height * 0.68));
    TextPainter(
      text: TextSpan(text: 'Pasig River', style: geoStyle),
      textDirection: TextDirection.ltr,
    )
      ..layout()
      ..paint(canvas, Offset(size.width * 0.27, size.height * 0.55));
    TextPainter(
      text: TextSpan(text: 'Marikina R.', style: geoStyle),
      textDirection: TextDirection.ltr,
    )
      ..layout()
      ..paint(canvas, Offset(size.width * 0.74, size.height * 0.22));

    // Defined double-edged tracks and stations
    for (final corridor in corridors) {
      if (corridor.stations.length < 2) continue;

      final casingPaint = Paint()
        ..color = isDark
            ? Colors.black.withValues(alpha: 0.65)
            : Colors.white.withValues(alpha: 0.95)
        ..strokeWidth = 9.5
        ..strokeCap = StrokeCap.round
        ..strokeJoin = StrokeJoin.round
        ..style = PaintingStyle.stroke;

      final railPaint = Paint()
        ..color = corridor.color
        ..strokeWidth = 5.6
        ..strokeCap = StrokeCap.round
        ..strokeJoin = StrokeJoin.round
        ..style = PaintingStyle.stroke;

      final path = Path();
      for (int i = 0; i < corridor.stations.length; i++) {
        final pt = Offset(
          corridor.stations[i].normPos.dx * size.width,
          corridor.stations[i].normPos.dy * size.height,
        );
        if (i == 0) {
          path.moveTo(pt.dx, pt.dy);
        } else {
          path.lineTo(pt.dx, pt.dy);
        }
      }
      canvas.drawPath(path, casingPaint);
      canvas.drawPath(path, railPaint);

      for (final st in corridor.stations) {
        final pt = Offset(
          st.normPos.dx * size.width,
          st.normPos.dy * size.height,
        );
        final isSelected = st.id == selectedStationId;

        if (isSelected) {
          canvas.drawCircle(
            pt,
            13.5,
            Paint()..color = corridor.color.withValues(alpha: 0.28),
          );
        }

        final radius = st.isInterchange ? 6.5 : (isSelected ? 7.0 : 4.2);
        canvas.drawCircle(
          pt,
          radius,
          Paint()..color = isDark ? const Color(0xFF0F172A) : Colors.white,
        );
        canvas.drawCircle(
          pt,
          radius,
          Paint()
            ..color = isDark ? Colors.white : Colors.black87
            ..strokeWidth = st.isInterchange ? 2.6 : 2.0
            ..style = PaintingStyle.stroke,
        );
        canvas.drawCircle(
          pt,
          radius * 0.55,
          Paint()..color = corridor.color,
        );

        if (st.labelOnMap || isSelected) {
          final labelPainter = TextPainter(
            text: TextSpan(
              text: st.name,
              style: TextStyle(
                fontSize: isSelected ? 9.5 : 8.5,
                fontWeight: isSelected ? FontWeight.w900 : FontWeight.w700,
                color: isDark ? Colors.white : Colors.black87,
                backgroundColor:
                    (isDark ? const Color(0xFF0F172A) : Colors.white)
                        .withValues(alpha: 0.86),
              ),
            ),
            textDirection: TextDirection.ltr,
          )..layout(maxWidth: 105);

          final dx = (pt.dx + 8)
              .clamp(4.0, size.width - labelPainter.width - 4.0)
              .toDouble();
          final dy = (pt.dy - 7)
              .clamp(4.0, size.height - labelPainter.height - 4.0)
              .toDouble();
          labelPainter.paint(canvas, Offset(dx, dy));
        }
      }
    }

    // Moving train markers
    for (final tr in trains) {
      final corridor = corridors.where((c) => c.id == tr.lineId).firstOrNull;
      if (corridor == null) continue;
      final pt = trainPosFn(tr, corridor);
      final active = tr.id == highlightedTrainId;

      canvas.drawCircle(
        pt,
        active ? 20.0 : 14.5,
        Paint()
          ..color = corridor.color.withValues(alpha: active ? 0.36 : 0.24),
      );

      final pill = RRect.fromRectAndRadius(
        Rect.fromCenter(
          center: pt,
          width: active ? 38 : 32,
          height: active ? 20 : 17,
        ),
        const Radius.circular(7),
      );
      canvas.drawRRect(pill, Paint()..color = corridor.color);
      canvas.drawRRect(
        pill,
        Paint()
          ..color = Colors.white
          ..strokeWidth = active ? 2.0 : 1.5
          ..style = PaintingStyle.stroke,
      );

      final tp = TextPainter(
        text: TextSpan(
          text: tr.id,
          style: TextStyle(
            color: Colors.white,
            fontSize: active ? 9.2 : 8.2,
            fontWeight: FontWeight.w900,
          ),
        ),
        textDirection: TextDirection.ltr,
      )..layout();
      tp.paint(
        canvas,
        Offset(pt.dx - tp.width / 2, pt.dy - tp.height / 2),
      );
    }

    // Corridor legend
    const legendW = 104.0;
    const legendH = 82.0;
    final legendRect = RRect.fromRectAndRadius(
      Rect.fromLTWH(
        size.width - legendW - 10,
        size.height - legendH - 10,
        legendW,
        legendH,
      ),
      const Radius.circular(10),
    );
    canvas.drawRRect(
      legendRect,
      Paint()
        ..color = (isDark ? const Color(0xFF1E293B) : Colors.white)
            .withValues(alpha: 0.95),
    );
    canvas.drawRRect(
      legendRect,
      Paint()
        ..color = Colors.grey.withValues(alpha: 0.35)
        ..style = PaintingStyle.stroke,
    );

    const items = [
      ('LRT-1', Color(0xFF15803D)),
      ('LRT-2', Color(0xFF2563EB)),
      ('MRT-3', Color(0xFFF59E0B)),
      ('PNR', Color(0xFFF97316)),
    ];
    for (int i = 0; i < items.length; i++) {
      final y = size.height - legendH - 1 + i * 18.0;
      canvas.drawCircle(
        Offset(size.width - legendW, y + 6),
        4.5,
        Paint()..color = items[i].$2,
      );
      TextPainter(
        text: TextSpan(
          text: items[i].$1,
          style: TextStyle(
            fontSize: 9.5,
            fontWeight: FontWeight.w800,
            color: isDark ? Colors.white : Colors.black87,
          ),
        ),
        textDirection: TextDirection.ltr,
      )
        ..layout()
        ..paint(canvas, Offset(size.width - legendW + 10, y));
    }
  }

  @override
  bool shouldRepaint(covariant _RailNetworkPainter oldDelegate) => true;
}

extension<T> on Iterable<T> {
  T? get firstOrNull => isEmpty ? null : first;
}