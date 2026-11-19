import json
import re
from datetime import datetime, timezone
from urllib.parse import urlparse
import requests
import streamlit as st


def is_valid_url(text: str) -> bool:
    try:
        parsed = urlparse(text.strip())
        return parsed.scheme in ("http", "https") and bool(parsed.netloc)
    except Exception:
        return False


def fetch_article_text(url: str) -> str:
    headers = {"User-Agent": "TruthCheckOSINT/1.0"}
    resp = requests.get(url, headers=headers, timeout=10)
    resp.raise_for_status()
    cleaned = re.sub(r"<(script|style).*?>.*?</\1>", " ", resp.text, flags=re.S | re.I)
    text = re.sub(r"<[^>]+>", " ", cleaned)
    text = re.sub(r"\s+", " ", text).strip()
    return text[:1500]


def extract_claim(raw_input: str) -> str:
    text = raw_input.strip()
    if is_valid_url(text):
        try:
            fetched = fetch_article_text(text)
            if fetched:
                text = fetched
        except Exception:
            pass
    sentences = re.split(r"(?<=[.!?])\s+", text)
    for s in sentences:
        s = s.strip()
        if len(s) >= 20:
            return s[:280]
    return text[:280]


def build_query(claim: str) -> str:
    stopwords = {
        "the", "a", "an", "and", "or", "but", "in", "on", "at", "to", "for",
        "of", "with", "by", "from", "is", "are", "was", "were", "be", "been",
        "has", "have", "had", "that", "this", "it", "as", "its", "into", "after",
        "before", "over", "under", "about", "new", "claimed", "claims", "reported"
    }
    words = re.findall(r"[A-Za-z0-9]{3,}", claim.lower())
    keywords = [w for w in words if w not in stopwords]
    selected = keywords[:6] if keywords else words[:5]
    return " ".join(selected)


def search_gdelt(query: str, max_records: int = 10) -> list[dict]:
    if not query.strip():
        return []
    params = {
        "query": query,
        "mode": "ArtList",
        "maxrecords": max_records,
        "format": "json",
    }
    headers = {"User-Agent": "TruthCheckOSINT/1.0"}
    resp = requests.get("https://api.gdeltproject.org/api/v2/doc/doc", params=params, headers=headers, timeout=12)
    resp.raise_for_status()
    data = resp.json()
    articles = data.get("articles") or []
    results = []
    for item in articles:
        url = item.get("url", "")
        domain = item.get("domain") or urlparse(url).netloc or "Unknown"
        title = item.get("title") or "Untitled Source"
        seendate = item.get("seendate") or ""
        results.append({
            "title": title.strip(),
            "publisher": domain.strip(),
            "date": seendate.strip(),
            "url": url.strip(),
            "language": item.get("language") or "Unknown",
        })
    return results


def assess_evidence(claim: str, sources: list[dict]) -> dict:
    claim_tokens = {
        w for w in re.findall(r"[a-z0-9]{3,}", claim.lower())
        if w not in {"the", "and", "for", "with", "that", "this", "from", "was", "were", "has", "have"}
    }
    negation_words = {"not", "no", "never", "false", "fake", "hoax", "debunked", "denies", "denied", "ban", "banned"}
    claim_has_negation = any(w in claim_tokens for w in negation_words)

    supporting = []
    contradicting = []
    unclear = []

    for src in sources:
        title_lower = src["title"].lower()
        title_tokens = set(re.findall(r"[a-z0-9]{3,}", title_lower))
        overlap = len(claim_tokens.intersection(title_tokens))
        ratio = overlap / max(len(claim_tokens), 1)
        src_has_negation = any(w in title_tokens for w in negation_words)

        entry = {
            "title": src["title"],
            "publisher": src["publisher"],
            "date": src["date"],
            "url": src["url"],
            "overlap_score": round(ratio, 2),
        }

        if ratio >= 0.35:
            if claim_has_negation != src_has_negation:
                entry["note"] = "Title shares key terms but differs on negation/refutation framing."
                contradicting.append(entry)
            else:
                entry["note"] = "Title matches multiple claim keywords."
                supporting.append(entry)
        else:
            entry["note"] = "Limited keyword overlap in headline; requires manual inspection."
            unclear.append(entry)

    total = len(sources)
    if total == 0:
        verdict = "Unclear"
        confidence = "Low"
    elif len(contradicting) > len(supporting) and len(contradicting) >= 1:
        verdict = "Contradicted"
        confidence = "Medium" if len(contradicting) >= 2 else "Low"
    elif len(supporting) >= 2 and len(supporting) > len(contradicting):
        verdict = "Supported"
        confidence = "Medium" if len(supporting) >= 3 else "Low"
    else:
        verdict = "Unclear"
        confidence = "Low"

    return {
        "extracted_claim": claim,
        "verdict": verdict,
        "confidence": confidence,
        "generated_at": datetime.now(timezone.utc).isoformat(),
        "supporting_points": supporting,
        "contradicting_points": contradicting,
        "unclear_points": unclear,
        "sources": sources,
    }


def main() -> None:
    st.set_page_config(page_title="TruthCheck OSINT", layout="wide")
    st.title("TruthCheck OSINT")
    st.caption("Public-source claim verification and source comparison prototype")

    st.info(
        "Responsible Use Notice: This tool only queries publicly available information and does not bypass paywalls, "
        "authentication, or access controls. Assessments reflect keyword/headline comparison across retrieved public "
        "sources and are not a definitive fact-checking authority."
    )

    input_mode = st.radio(
        "Select input type",
        ["Written Claim", "News Article URL", "Social Media Post Text"],
        horizontal=True,
    )

    placeholder_map = {
        "Written Claim": "Enter a factual claim to investigate...",
        "News Article URL": "https://example.com/news-article",
        "Social Media Post Text": "Paste public social media post text here...",
    }

    user_input = st.text_area("Input", placeholder=
