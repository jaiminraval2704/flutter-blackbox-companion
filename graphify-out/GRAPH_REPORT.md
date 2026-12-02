# Graph Report - flutter_blackbox_companion  (2026-12-02)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 462 nodes · 561 edges · 20 communities
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `21d1df97`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16

## God Nodes (most connected - your core abstractions)
1. `_AnimatedListItemState` - 4 edges
2. `_StatCardState` - 4 edges
3. `_AuthScreenState` - 4 edges
4. `_ConnectionScreenState` - 4 edges
5. `_DashboardScreenState` - 4 edges
6. `_PremiumDeviceCardState` - 4 edges
7. `_PulsingDotState` - 4 edges
8. `ReportScreen` - 3 edges
9. `_ReportScreenState` - 3 edges
10. `SupportScreen` - 3 edges

## Surprising Connections (you probably didn't know these)
- `ReportScreen` --inherits--> `StatefulWidget`  [EXTRACTED]
  lib/features/report/presentation/screens/report_screen.dart → None  _Bridges community 4 → community 9_
- `SupportScreen` --inherits--> `StatefulWidget`  [EXTRACTED]
  lib/features/support/presentation/screens/support_screen.dart → None  _Bridges community 5 → community 9_

## Import Cycles
- None detected.

## Communities (20 total, 0 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.02
Nodes (92): ../../../../core/widgets/stat_card.dart, ../../../../core/widgets/upgrade_banner.dart, ../../data/firebase_service.dart, _activeLogLevels, _badgePill, build, _buildContentArea, _buildCrashesView (+84 more)

### Community 1 - "Community 1"
Cohesion: 0.04
Nodes (47): ../../auth/data/auth_service.dart, DateTime, DateTime? get, _clearSubscriptions, _connectedAt, crashes, _debouncedNotify, _debounceTimer (+39 more)

### Community 2 - "Community 2"
Cohesion: 0.06
Nodes (33): dart:async, FirebaseAuth, DefaultFirebaseOptions, web, _auth, continueAsGuest, displayName, email (+25 more)

### Community 3 - "Community 3"
Cohesion: 0.06
Nodes (33): dart:math, ../../../dashboard/data/firebase_service.dart, build, _buildConnectCard, _buildHistoryCard, _buildReportsList, _buildSessionsList, _connectToSession (+25 more)

### Community 4 - "Community 4"
Cohesion: 0.06
Nodes (32): ../../../../core/utils/report_image_cache.dart, build, _buildError, _buildReport, _buildScreenshotCard, _crashCard, createState, dispose (+24 more)

### Community 5 - "Community 5"
Cohesion: 0.06
Nodes (32): dart:js_interop, JSFunction?, build, _buildCreatorCard, _buildHeader, _buildHeroBanner, _buildInternationalSupportCard, _buildUpiPaymentCard (+24 more)

### Community 6 - "Community 6"
Cohesion: 0.06
Nodes (30): Animation, AnimationController, ../../../../core/widgets/glass_container.dart, ../../data/auth_service.dart, Duration, build, child, _controller (+22 more)

### Community 7 - "Community 7"
Cohesion: 0.08
Nodes (24): bool get, ChangeNotifier, dart:convert, _channel, connect, disconnect, _instance, _isConnected (+16 more)

### Community 8 - "Community 8"
Cohesion: 0.08
Nodes (25): canExport, canShareSessions, canUseAlerts, canUseTeamWorkspace, configFor, enterprise, free, hasPrioritySupport (+17 more)

### Community 9 - "Community 9"
Cohesion: 0.15
Nodes (22): AnimatedListItem, _AnimatedListItemState, StatCard, _StatCardState, AuthScreen, _AuthScreenState, ConnectionScreen, _ConnectionScreenState (+14 more)

### Community 10 - "Community 10"
Cohesion: 0.13
Nodes (14): dart:ui, double?, EdgeInsetsGeometry?, backgroundColor, blur, borderColor, borderRadius, build (+6 more)

### Community 11 - "Community 11"
Cohesion: 0.13
Nodes (14): IconData, build, color, _controller, createState, dispose, _fadeAnim, icon (+6 more)

### Community 12 - "Community 12"
Cohesion: 0.18
Nodes (10): core/services/firebase_options.dart, features/auth/presentation/screens/auth_screen.dart, features/connection/presentation/screens/connection_screen.dart, features/dashboard/presentation/screens/dashboard_screen.dart, features/pricing/presentation/screens/pricing_screen.dart, features/report/presentation/screens/report_screen.dart, features/support/presentation/screens/support_screen.dart, build (+2 more)

### Community 13 - "Community 13"
Cohesion: 0.18
Nodes (10): background_color, description, display, icons, name, orientation, prefer_related_applications, short_name (+2 more)

### Community 14 - "Community 14"
Cohesion: 0.20
Nodes (9): build, _buildBillingToggle, _buildCurrencyTab, _buildCurrencyToggle, _buildPricingCard, createState, _isAnnual, _isINR (+1 more)

### Community 15 - "Community 15"
Cohesion: 0.22
Nodes (8): Color, int?, current, max, message, onUpgrade, package:flutter/material.dart, VoidCallback?

### Community 16 - "Community 16"
Cohesion: 0.40
Nodes (5): GlassContainer, UpgradeBanner, _PremiumInfoRow, BlackBoxCompanionApp, StatelessWidget

## Knowledge Gaps
- **321 isolated node(s):** `_activeLogLevels`, `_badgePill`, `build`, `_buildContentArea`, `_buildCrashesView` (+316 more)
  These have ≤1 connection - possible missing edges or undocumented components.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `_PremiumInfoRow` connect `Community 16` to `Community 0`?**
  _High betweenness centrality (0.005) - this node is a cross-community bridge._
- **Why does `_DashboardScreenState` connect `Community 9` to `Community 0`?**
  _High betweenness centrality (0.004) - this node is a cross-community bridge._
- **Why does `_exportHAR` connect `Community 6` to `Community 0`?**
  _High betweenness centrality (0.004) - this node is a cross-community bridge._
- **What connects `_activeLogLevels`, `_badgePill`, `build` to the rest of the system?**
  _321 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.021505376344086023 - nodes in this community are weakly interconnected._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.041666666666666664 - nodes in this community are weakly interconnected._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.05714285714285714 - nodes in this community are weakly interconnected._