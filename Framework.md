## MetaGraffit is a trifecta of trifectas

### 1. MetaGraffiti is separated into three core projects

1. `MetaGraffiti.Base` [Contains the core framework](https://github.com/DesignedSimplicity/MetaGraffiti/tree/master/MetaGraffiti.Base)
2. `MetaGraffiti.Base.Tests` [Test coverage for the core framework](https://github.com/DesignedSimplicity/MetaGraffiti/tree/master/MetaGraffiti.Base.Tests)
3. `MetaGraffiti.Web.Admin` [User interface for the management portal](https://github.com/DesignedSimplicity/MetaGraffiti/tree/master/MetaGraffiti.Web.Admin)

### 2. MetaGraffiti.Base hosts three root namespaces

1. `Common` Type/string helpers, interfaces and extensions used across all projects
2. `Modules` Complex interdependent business classes segmented into discrete functional groups
3. `Services` Aggregates internal and external functionality into discrete consumable components

### 3. Modules each contain three common components

1. `Base` Hosts module specific interfaces, enumerations and constants
2. `Data` Simple classes which represent a set of attributes for an entity
3. `Info` Wraps one or more `Data` classes into a complex entity representation

#### Code Examples

##### Interfaces
``` csharp
using System;
using System.Collections.Generic;

namespace MetaGraffiti.Base.Modules.Geo
{
	// ==================================================
	// Interfaces

	/// <summary>
	/// 2 dimensional point with latitude and longitude
	/// </summary>
	public interface IGeoLatLon
	{
		double Latitude { get; }
		double Longitude { get; }
	}

	/// <summary>
	/// 3 dimensional point including elevation
	/// </summary>
	public interface IGeoCoordinate : IGeoLatLon
	{
		double? Elevation { get; }
	}

	/// <summary>
	/// 4 dimensional point including a timestamp
	/// </summary>
	public interface IGeoPoint : IGeoCoordinate
	{
		DateTime? Timestamp { get; }
	}

	/// <summary>
	/// 4 dimensional point with an orientation
	/// </summary>
	public interface IGeoPosition : IGeoPoint
	{
		GeoDirection Direction { get; }
	}


	// --------------------------------------------------
	public interface IGeoPerimeter
	{
		double Area { get; }
		IGeoLatLon Center { get; }
		IGeoLatLon NorthWest { get; }
		IGeoLatLon SouthEast { get; }
		IEnumerable<IGeoLatLon> Points { get; }
		bool Contains(IGeoLatLon point);
		bool Contains(IGeoPerimeter point);
	}


	// --------------------------------------------------
	public interface IGeoPoliticalData
	{
		string Country { get; }
		string Region { get; }
		string Timezone { get; }
	}
}
```

##### GeoCountryData
``` csharp
namespace MetaGraffiti.Base.Modules.Geo.Data
{
    public class GeoCountryData
    {
		// ==================================================
		// Constructors
		public GeoCountryData(GeoContinents continent, int id, int division, string iso2, string iso3, string oc, string name, string nameLong, string local, string localLong, string abbr10, string abbr15, string abbr30, double latCenter, double lonCenter, double latNorthWest, double lonNorthWest, double latSouthEast, double lonSouthEast)
		{
			Continent = continent;
			CountryID = id;
			Division = division;

			ISO2 = iso2.ToUpperInvariant();
			ISO3 = iso3.ToUpperInvariant();
			OC = oc.ToUpperInvariant();

			Name = name;
			NameLong = nameLong;
			NameLocal = local;
			NameLocalLong = localLong;

			Abbr10 = abbr10;
			Abbr15 = abbr15;
			Abbr30 = abbr30;

			Center = new GeoPosition(latCenter, lonCenter);
			Bounds = new GeoRectangle(latNorthWest, lonNorthWest, latSouthEast, lonSouthEast);
		}

		// ==================================================
		// Properties
		public int CountryID { get; private set; }

		public IGeoLatLon Center { get; private set; }
		public GeoRectangle Bounds { get; private set; }
		public GeoContinents Continent { get; private set; }

		public int Division { get; private set; }

		public string ISO2 { get; private set; }
		public string ISO3 { get; private set; }
		public string OC { get; private set; }

		public string Abbr10 { get; private set; }
		public string Abbr15 { get; private set; }
		public string Abbr30 { get; private set; }

		public string Name { get; private set; }
		public string NameLocal { get; private set; }
		public string NameLong { get; private set; }
		public string NameLocalLong { get; private set; }
	}
}
```

##### GeoCountryInfo
``` csharp
using System;
using System.Collections.Generic;
using System.Linq;

using MetaGraffiti.Base.Common;
using MetaGraffiti.Base.Modules.Geo.Data;

namespace MetaGraffiti.Base.Modules.Geo.Info
{
	public class GeoCountryInfo
	{
		// ==================================================
		// Internals
		protected GeoCountryData _data;


		// ==================================================
		// Constructors
		public GeoCountryInfo(GeoCountryData data) { _data = data; }


		// ==================================================
		// Properties

		// --------------------------------------------------
		// Inferred
		public int CountryID => _data.CountryID;

		public IGeoLatLon Center => _data.Center;
		public IGeoPerimeter Bounds => _data.Bounds;
		public GeoContinents Continent => _data.Continent;

		public int Division => _data.Division;

		public string ISO2 => _data.ISO2;
		public string ISO3 => _data.ISO3;
		public string OC => _data.OC;

		public string Abbr10 => _data.Abbr10;
		public string Abbr15 => _data.Abbr15;
		public string Abbr30 => _data.Abbr30;

		public string Name => _data.Name;
		public string NameLocal => _data.NameLocal;
		public string NameLong => _data.NameLong;
		public string NameLocalLong => _data.NameLocalLong;

		// --------------------------------------------------
		// Derived
		public IEnumerable<GeoRegionInfo> Regions { get { return GeoRegionInfo.ListByCountry(CountryID); } }
		public bool HasRegions { get { return Regions != null && Regions.Any(); } }

		// --------------------------------------------------
		// Instance
		public GeoTimezoneInfo Timezone { get; set; }


		// ==================================================
		// Methods
		public bool IsSame(GeoCountryInfo country)
		{
			if (country == null) return false;
			return (CountryID == country.CountryID);
		}

		// ==================================================
		// Properties

		// --------------------------------------------------
		// Methods
		public static List<GeoCountryInfo> All { get { return Cache.ToInfo().ToList(); } }

		// --------------------------------------------------
		// Methods
		public static GeoCountryInfo ByID(int countryID)
		{
			return Cache.FirstOrDefault(x => x.CountryID == countryID).ToInfo();
		}

		public static GeoCountryInfo ByISO(string iso)
		{
			if (String.IsNullOrWhiteSpace(iso)) return null;

			if (iso.Length == 2)
				return Cache.FirstOrDefault(x => x.ISO2 == iso.ToUpperInvariant()).ToInfo();
			else if (iso.Length == 3)
				return Cache.FirstOrDefault(x => x.ISO3 == iso.ToUpperInvariant()).ToInfo();
			else
				return null;
		}

		public static GeoCountryInfo ByName(string name, bool deep = false)
		{
			if (String.IsNullOrWhiteSpace(name)) return null;

			var c = Cache.FirstOrDefault(x => String.Compare(x.Name, name, true) == 0);
			if (c == null && deep)
			{
				c = Cache.FirstOrDefault(x => String.Compare(x.NameLocal, name, true) == 0);
				if (c == null) c = Cache.FirstOrDefault(x => String.Compare(x.NameLong, name, true) == 0);
				if (c == null) c = Cache.FirstOrDefault(x => String.Compare(x.NameLocalLong, name, true) == 0);
			}

			return c.ToInfo();
		}

		public static GeoCountryInfo Find(string text)
		{
			if (String.IsNullOrWhiteSpace(text)) return null;

			text = text.Trim();

			var id = TypeConvert.ToInt(text);
			if (id > 0) return ByID(id);

			if (text.Length == 2 || text.Length == 3) return ByISO(text);

			var c = Cache.FirstOrDefault(x => String.Compare(x.Name, text, true) == 0);
			if (c == null)
			{
				c = Cache.FirstOrDefault(x => String.Compare(x.NameLocal, text, true) == 0);
				if (c == null) c = Cache.FirstOrDefault(x => String.Compare(x.NameLong, text, true) == 0);
				if (c == null) c = Cache.FirstOrDefault(x => String.Compare(x.NameLocalLong, text, true) == 0);
			}

			if (c == null)
			{
				text = TextMutate.StripAccents(text);
				c = Cache.FirstOrDefault(x => String.Compare(x.NameLocal, text, true) == 0);
				if (c == null) c = Cache.FirstOrDefault(x => String.Compare(x.NameLong, text, true) == 0);
				if (c == null) c = Cache.FirstOrDefault(x => String.Compare(x.NameLocalLong, text, true) == 0);
			}

			return c.ToInfo();
		}

		public static IEnumerable<GeoCountryInfo> ListByLocation(IGeoLatLon point)
		{
			return Cache.Where(x => x.Bounds.Contains(point)).ToInfo();
		}

		public static List<GeoCountryInfo> ListAsDistinct(IEnumerable<string> countries)
		{
			var list = new List<GeoCountryInfo>();
			foreach (var c in countries)
			{
				var country = Find(c);
				if (country != null && !list.Any(x => x.CountryID == country.CountryID)) list.Add(country);
			}
			return list.OrderBy(x => x.Name).ToList();
		}

		public static List<GeoCountryInfo> DistinctList(IEnumerable<GeoCountryInfo> countries)
		{
			return ListAsDistinct(countries.Select(x => x.ISO2));
		}

		// --------------------------------------------------
		// Globals
		private static bool _initialized = false;
		private static List<GeoCountryData> _cache = new List<GeoCountryData>();
		private static IEnumerable<GeoCountryData> Cache { get { if (!_initialized) Initialize(); return _cache; } }

		private static void Initialize()
		{
			lock (_cache)
			{
				// check if we are already initialized after a wait
				if (_initialized) return;

				#region Countries

				_cache.Add(new GeoCountryData(GeoContinents.Asia, 4, 2, "AF", "AFG", "AF", "Afghanistan", "Islamic Republic of Afghanistan", "Afghanestan", "Jomhuri-ye Eslami-ye Afghanestan", "AFG", "Afghanistan", "Afghanistan", 33.939110, 67.709953, 38.490876, 60.517000, 29.377200, 74.889861));
				/*
				...
				*/
				_cache.Add(new GeoCountryData(GeoContinents.Africa, 894, 2, "ZM", "ZMB", "ZM", "Zambia", "Republic of Zambia", "", "", "Zambia", "Zambia", "Zambia", -13.133897, 27.849332, -8.203283, 21.996387, -18.077418, 33.702221));

				#endregion

				// set initialized flag
				_initialized = true;
			}
		}
	}
}
```


